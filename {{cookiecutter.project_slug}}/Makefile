.PHONY: build build-typecheck bundle_install cicoverage citypecheck citest citypecoverage clean clean-coverage clean-typecheck clean-typecoverage coverage default docs feature gem_dependencies help overcommit post_cookiecutter_sync quality rbs_collection_install repl report-coverage rubocop rubocop-ratchet spec test typecheck typecoverage update_from_cookiecutter yard
.DEFAULT_GOAL := default

define PRINT_HELP_PYSCRIPT
import re, sys

for line in sys.stdin:
	match = re.match(r'^([a-zA-Z_-]+):.*?## (.*)$$', line)
	if match:
		target, help = match.groups()
		print("%-20s %s" % (target, help))
endef
export PRINT_HELP_PYSCRIPT

help:
	@python -c "$$PRINT_HELP_PYSCRIPT" < $(MAKEFILE_LIST)

default: clean-typecoverage build typecheck typecoverage clean-coverage test coverage overcommit_branch quality rubocop-ratchet ## run default typechecking, tests and quality

SOURCE_FILE_GLOBS = ['{config,lib,app,script,spec,feature}/**/*.rb', 'ext/**/*.{c,rb}']

SOURCE_FILES := $(shell ruby -e "puts Dir.glob($(SOURCE_FILE_GLOBS))")

start: ## run code continously and watch files for changes
	echo "Teach me how to 'make start'"
	exit 1

SORD_GEN_OPTIONS = --replace-errors-with-untyped --exclude-messages OMIT --no-regenerate #  --hide-private

rbi/{{cookiecutter.project_slug}}.rbi: yardoc.installed sorbet/config | tapioca.installed .gem_rbs_collection/.keepme ## Generate Sorbet types from Yard docs
	bin/parlour run --trace # creates RBI file from from RBI inline annotations in code
	bin/sord gen $(SORD_GEN_OPTIONS) rbi/{{cookiecutter.project_slug}}-sord.rbi # YARD to RBI
	cat rbi/{{cookiecutter.project_slug}}-parlour.rbi rbi/{{cookiecutter.project_slug}}-sord.rbi > rbi/{{cookiecutter.project_slug}}.rbi
	rm -f rbi/{{cookiecutter.project_slug}}-sord.rbi rbi/{{cookiecutter.project_slug}}-parlour.rbi
#	sed -i.bak -e 's/^# typed: strong/# typed: ignore/' rbi/{{cookiecutter.project_slug}}.rbi
	rm -f rbi/{{cookiecutter.project_slug}}.rbi.bak
	touch rbi/{{cookiecutter.project_slug}}.rbi

sig/{{cookiecutter.project_slug}}.rbs: yardoc.installed .gem_rbs_collection/.keepme ## Generate RBS file
	rm -f sig/{{cookiecutter.project_slug}}.rbs
	bin/sord gen $(SORD_GEN_OPTIONS) sig/{{cookiecutter.project_slug}}.rbs # YARD to RBS

YARD_PLUGIN_OPTS = --plugin yard-sorbet --plugin yard-solargraph

# IMPORTANT: if you change the source globs/excludes below, bump the
# ruby-types-vN- cache prefix in .circleci/config.yml.
#
# YARD's .yardoc database (cached in CI) is incremental and additive: it
# never drops objects for files that leave the source set, so a database
# built under one set of YARD_OPTS stays contaminated for those files
# forever once restored.  CI fallback cache keys omit the Makefile
# checksum, so a Makefile change alone will still restore the old
# .yardoc.  Bumping the cache prefix forces a clean rebuild and avoids
# shipping stale types (e.g. test-only TestDate/TestTasks) in sig/rbi.
YARD_OPTS = $(YARD_PLUGIN_OPTS) -c .yardoc --output-dir yardoc --backtrace --exclude '^config/' --exclude '^spec/' --exclude '^feature/' '{lib,app}/**/*.rb' 'ext/**/*.{c,rb}'

types.installed: tapioca.installed Gemfile.lock Gemfile.lock.installed rbi/{{cookiecutter.project_slug}}.rbi sorbet/tapioca/require.rb sorbet/config ## Ensure typechecking dependencies are in place
	bin/solargraph gems
	bin/yard gems $(YARD_PLUGIN_OPTS) 2>&1 || bin/yard gems --safe $(YARD_PLUGIN_OPTS) 2>&1 || bin/yard gems $(YARD_PLUGIN_OPTS) 2>&1
	# bin/solargraph scan 2>&1
	bin/spoom srb bump || true
	# spoom rudely updates timestamps on files, so let's keep up by
	# touching yardoc.installed so we don't end up in a vicious
	# cycle
	touch yardoc.installed rbi/{{cookiecutter.project_slug}}.rbi
	# bin/solargraph scan 2>&1
	touch types.installed

build: bundle_install pip_install build-typecheck ## Update 3rd party packages as well and produce any artifacts needed from code

sorbet/machine_specific_config:
	echo "--cache-dir=$$HOME/.sorbet-cache" > sorbet/machine_specific_config

sorbet/rbi/todo.rbi: sorbet/tapioca/require.rb rbi/{{cookiecutter.project_slug}}.rbi tapioca.installed
	bin/tapioca todo

build-typecheck: Gemfile.lock.installed rbs_collection.lock.yaml rbs_collection_install types.installed sorbet/machine_specific_config sorbet/rbi/todo.rbi ## Fetch information that type checking depends on

# Named after the inputs' content, not their mtimes, which CI checkouts
# set to commit times: inputs the ruby-types cache has seen skip the
# update and leave the lock's mtime alone.
RBS_LOCK_STAMP := .make/rbs/inputs_$(shell cat Gemfile.lock rbs_collection.yaml | cksum | cut -d' ' -f1)

rbs_collection.lock.yaml: Gemfile.lock rbs_collection.yaml
	# rbs collection update installs the collection too, and rewrites
	# an unchanged lock; keep its mtime then, so the collection install
	# and everything built from it stay current.
	if [ ! -f $(RBS_LOCK_STAMP) ] || [ ! -f rbs_collection.lock.yaml ]; \
	then \
	  mkdir -p .make/rbs; \
	  rm -f .make/rbs/lock.before; \
	  if [ -f rbs_collection.lock.yaml ]; \
	  then \
	    cp -p rbs_collection.lock.yaml .make/rbs/lock.before; \
	  fi; \
	  bin/rbs collection update; \
	  rm -f .make/rbs/inputs_*; \
	  touch $(RBS_LOCK_STAMP); \
	  if cmp -s .make/rbs/lock.before rbs_collection.lock.yaml; \
	  then \
	    touch -r .make/rbs/lock.before rbs_collection.lock.yaml; \
	  else \
	    touch rbs_collection.lock.yaml .gem_rbs_collection/.keepme; \
	  fi; \
	  rm -f .make/rbs/lock.before; \
	fi

rbs_collection.yaml:
	bin/rbs collection init

.gem_rbs_collection/.keepme: rbs_collection.lock.yaml
	# Ensure that the gem rbs collection is installed
	bin/rbs collection install
	touch .gem_rbs_collection/.keepme

rbs_collection_install: rbs_collection.lock.yaml ## Bring .gem_rbs_collection in line with the lock
	bin/rbs collection install

ci-build-typecheck: build-typecheck  ## Ensure cache is filled for CI to save regardless of actions run
	bin/solargraph gems

# Only create this once, so no dependencies
sorbet/tapioca/require.rb:
	make sorbet/machine_specific_config vendor/.keep
	bin/tapioca init

tapioca.installed: sorbet/tapioca/require.rb Gemfile.lock.installed ## Install Tapioca-generated type information
	make sorbet/machine_specific_config
	bin/tapioca gems
	bin/tapioca annotations
#	bin/tapioca dsl
	touch tapioca.installed

yardoc.installed: Makefile $(wildcard config/annotations_*.rb) $(SOURCE_FILES) ## Generate YARD documentation
	bin/yard doc $(YARD_OPTS)
	touch yardoc.installed

yard: yardoc.installed ## Generate YARD documentation

docs: ## Generate YARD documentation
	@rake doc

clean-typecheck: ## Refresh the easily-regenerated information that type checking depends on
	rm -fr .yardoc/ rbi/{{cookiecutter.project_slug}}.rbi types.installed yardoc.installed sig/{{cookiecutter.project_slug}}.rbs || true
{% if cookiecutter.use_checkoff %}	rm -fr ../checkoff/.yardoc || true
{% endif %}	echo all clear

realclean-typecheck: clean-typecheck ## Remove all type checking artifacts
	bin/solargraph clear || true
	rm -fr rbi/*.rbi
	rm -fr ~/.cache/solargraph
	rm -f tapioca.installed

realclean: clean realclean-typecheck
	rm -fr vendor/bundle .bundle/config
	rm -f .make/*
	rm -f *.installed

SORBET_TC_OPTIONS = --suppress-error-code 4010 # --suppress-error-code 4002

srb: build-typecheck ## Run Sorbet typechecker
	bin/srb tc $(SORBET_TC_OPTIONS)

solargraph: solargraph-strong ## Run Solargraph typechecker

solargraph-normal: build-typecheck ## Run Solargraph typechecker
	bin/solargraph typecheck --level normal

solargraph-typed: build-typecheck ## Run Solargraph typechecker
	bin/solargraph typecheck --level typed

solargraph-strict: build-typecheck ## Run Solargraph typechecker
	bin/solargraph typecheck --level strict

solargraph-strong: build-typecheck ## Run Solargraph typechecker
	bin/solargraph typecheck --level strong

typecheck: build-typecheck srb solargraph ## validate types in code and configuration

citypecheck: ci-build-typecheck srb ci-solargraph ## Run type check from CircleCI

ci-solargraph: ## Run Solargraph typechecker in CI
	bin/solargraph typecheck --level strong

typecoverage: typecheck ## Run type checking and then ratchet coverage in metrics/

clean-typecoverage: ## Clean out type-related coverage previous results to avoid flaky results

citypecoverage: citypecheck ## Run type checking, ratchet coverage, and then complain if ratchet needs to be committed

config/env: config/env.1p  ## Create file suitable for docker-compose usage
	cat config/env.1p | cut -d= -f1 > config/env

requirements_dev.txt.installed: requirements_dev.txt
	pip install -q --disable-pip-version-check -r requirements_dev.txt
	touch requirements_dev.txt.installed

pip_install: requirements_dev.txt.installed ## Install Python dependencies

Gemfile.lock: Gemfile .bundle/config
	if [ ! -f Gemfile.lock ]; then \
	  bundle install; \
	else \
	  bundle lock; \
	fi

.bundle/config:
	touch .bundle/config

gem_dependencies: .bundle/config

# Ensure any Gemfile.lock changes, even pulled from git, ensure a
# bundle is installed.
Gemfile.lock.installed: Gemfile vendor/.keep
	bundle install
	# bundle install rewrites Gemfile.lock even when nothing changes,
	# which would leave vendor/.keep out of date for the next make.
	touch vendor/.keep Gemfile.lock.installed

vendor/.keep: Gemfile.lock .ruby-version
	make gem_dependencies
	bundle install
	touch vendor/.keep

bundle_install: Gemfile.lock.installed ## Install Ruby dependencies

clear_metrics: ## remove or reset result artifacts created by tests and quality tools
	bin/rake clear_metrics || true

clean: clear_metrics clean-typecoverage clean-typecheck clean-coverage ## remove all built artifacts

test: spec feature ## run tests quickly

citest: test ## Run unit tests from CircleCI

overcommit: ## run precommit quality checks
	bin/overcommit --run

overcommit_branch: ## run precommit quality checks only on changed files
	bin/overcommit --run --diff origin/main

quality: overcommit ## run precommit quality checks

rubocop: ## Run rubocop
	@bin/rubocop

rubocop-ratchet: rubocop ## Run rubocop and then ratchet numbers of errors in todo file
	@bin/rubocop --regenerate-todo --no-exclude-limit --auto-gen-only-exclude --no-auto-gen-timestamp
	@if [ -f .rubocop_todo.yml ]; \
	  then \
	    git diff --exit-code .rubocop.yml; \
	    git diff --exit-code .rubocop_todo.yml; \
	fi

spec: ## Run lower-level tests
	@bin/rake spec

feature: ## Run higher-level tests
	@bin/rake feature

repl: bundle_install ## Launch an interactive development shell
	@bin/rake repl

clean-coverage: clear_metrics ## Clean out previous output of test coverage to avoid flaky results from previous runs

coverage: test report-coverage ## check code coverage
	@bin/rake undercover

report-coverage: test ## Report summary of coverage to stdout, and generate HTML, XML coverage report

update_apt: .make/apt_updated

.make/apt_updated:
	sudo DEBIAN_FRONTEND=noninteractive apt-get update -y
	touch .make/apt_updated

cicoverage: citest coverage ## check code coverage

update_from_cookiecutter: ## Bring in changes from template project used to create this repo
	bin/cookiecutter_project_upgrader.sh
	@$(MAKE) post_cookiecutter_sync

post_cookiecutter_sync: ## Ecosystem-specific steps after template sync
	git checkout --theirs sorbet/rbi/gems || true
	bundle update --conservative json nokogiri rack rexml yard brakeman || true
	( make build && git add Gemfile.lock ) || true
	bin/spoom srb bump || true
