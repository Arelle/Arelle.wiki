# Visual Studio Code Developer Config

[Contributed](https://github.com/Arelle/Arelle/issues/395#issuecomment-1268733683) by @ggravlingen (Patrik Lindgren).

OK, so this is what I have for VS code. The bash script in the end is what downloads the conformance suites.

1. Create a folder in <repo root> named `.devcontainer`. Put four files in this folder:
- `devcontainer.json`
- `requirements_system_dev.txt`
- `Dockerfile.dev`
- `bootstrap.sh`

Contents of `devcontainer.json`. Note that `python.testing.pytestArgs` filters out tests that fail. If the conformance suite data for these tests are available these probably don't need to be filtered out.
```
{
	"name": "Arelle dev container",
	"context": "..",
	"dockerFile": "Dockerfile.dev",
	"postStartCommand": ".devcontainer/bootstrap.sh",
	"containerEnv": {
		"DEVCONTAINER": "1"
	},
	"settings": {
		"python.pythonPath": "/opt/.venv/bin/python",
		"python.defaultInterpreterPath": "/opt/.venv/bin/python",
		"python.terminal.activateEnvInCurrentTerminal": true,
		"python.linting.enabled": true,
		"python.testing.pytestArgs": [
			"--continue-on-collection-errors",
			"--ignore=tests/integration_tests/validation/EFM/test_efm_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/XBRL/test_ixbrl_1_1_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/XBRL/test_lrr_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/XBRL/test_xbrl_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/XBRL/test_xbrl_dimensions_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/XBRL/test_xbrl_table_linkbase_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/formula/test_assertion_severity_2_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/formula/test_formula_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/formula/test_formula_function_registry_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/XBRL/test_xbrl_extensible_enumerations_1_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/XBRL/test_xbrl_extensible_enumerations_2_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/XBRL/test_xbrl_oim_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/XBRL/test_xbrl_taxonomy_packages_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/XBRL/test_xbrl_transformation_registry_3_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/XBRL/test_xbrl_transformation_registry_4_conformance_suite.py",
			"--ignore=tests/integration_tests/validation/XBRL/test_xbrl_transformation_registry_5_conformance_suite.py"
		],
		"files.trimTrailingWhitespace": true,
		"python.languageServer": "Pylance",
		"python.testing.unittestEnabled": false,
		"python.testing.pytestEnabled": true
	},
	"extensions": [
		"ms-python.vscode-pylance",
		"visualstudioexptteam.vscodeintellicode"
	]
}
```

Contents of `Dockerfile.dev`
```
ARG VARIANT=3.9-bullseye
FROM mcr.microsoft.com/vscode/devcontainers/python:0-${VARIANT}

ENV VIRTUAL_ENV=/opt/.venv
ENV FILE_LOCATION "/usr/src/app"
ENV PATH="$VIRTUAL_ENV/bin:$PATH"
ENV LOCAL_USER="vscode"

USER $LOCAL_USER

COPY . $FILE_LOCATION

WORKDIR $FILE_LOCATION

# Install base system requirements
RUN sudo apt-get update \
    && xargs sudo  apt-get install -y  < .devcontainer/requirements_system_dev.txt \
    && sudo apt-get clean \
    && sudo apt-get autoremove

RUN sudo python3 -m venv $VIRTUAL_ENV && \
    sudo chown -R $LOCAL_USER:$LOCAL_USER ${VIRTUAL_ENV} && \
    . $VIRTUAL_ENV/bin/activate && \
    python3 -m pip install --upgrade setuptools wheel && \
    python3 -m pip install -r $FILE_LOCATION/requirements-dev.txt
```

Contents of `requirements_system_dev.txt`

```
unixodbc-dev
wget
```

Contents of `bootstrap.sh`. Make sure this file is executable by running `chmod +x bootstrap.sh`

```
#!/bin/sh

# Create directories for confirmance suites used in tests
mkdir -p tests/resources/conformance_suites/utr/registry \
    && mkdir -p tests/resources/conformance_suites/utr/structure

# test_esef_ixbrl_conformance_suite.py
# test_esef_xhtml_conformance_suite.py
curl https://www.esma.europa.eu/sites/default/files/library/esef_conformance_suite_2021.zip > tests/resources/conformance_suites/esef_conformance_suite_2021.zip

# test_assertion_severity_2_conformance_suite.py
curl -L https://xbrl.org/Specification/formula/REC-2011-10-24/conformance/formula-conformance-2022-07-21.zip > tests/resources/conformance_suites/abc123.zip

# test_utr_conformance_suite.py
curl https://www.xbrl.org/utr/utr-conf-cr-2013-05-17.zip > tests/resources/conformance_suites/utr/registry/utr-conf-cr-2013-05-17.zip
curl https://www.xbrl.org/2013/utr-structure-conf-cr-2013-11-18.zip > tests/resources/conformance_suites/utr/structure/utr-structure-conf-cr-2013-11-18.zip

# test_xbrl_conformance_suite.py
curl http://www.xbrl.org/2014/XBRL-CONF-2014-12-10.zip > tests/resources/conformance_suites/XBRL-CONF-2014-12-10.zip

# Unknown
curl https://www.sec.gov/info/edgar/ednews/efmtest/efm-62-220621.zip > tests/resources/conformance_suites/efm-62-220621.zip

```