<!-- TOC -->

- [Prerequisites](#prerequisites)
- [Installing from public pypy repository (preferred method)](#1-installing-from-our-artifactory-pypi-repository)
- [Installing from github release](#2-installing-from-our-githubibmcom-release-page)
- [Installing from source code](#3-installing-from-source-code)
<!-- /TOC -->

## Prerequisites

- We support only native Linux (x86_64) or MacOS (x86_64) / (Arm64).

  Windows users can easily install Microsoft's excellent [Windows Subsystem for Linux 2 (WSL2)](https://docs.microsoft.com/en-us/windows/wsl/install) and work from there since it gives you a native Linux environment that [integrates very well with Visual Studio Code](https://code.visualstudio.com/docs/remote/wsl).

- **If you're using a Mac**

  - You need to have the Xcode command line developer tools installed. You can do this by entering `xcode-select --install` from a terminal session and following the installer's directions from there;

  - There have been some reported issues installing xgboost on the Mac. For example see [this issue](https://github.com/dmlc/xgboost/issues/4477). The workaround there seems to be to make sure you have brew installed and do `brew install libomp`.

- The SAIL currently requires python >=3.8 and <=3.9. Any python interpreter in this version range should do but we **strongly** recommend that you use an anonconda/miniconda-based virtual environment. We recommend creating a dedicated virtual environment (e.g,. `conda) to avoid dependency clashes with other python libraries you might use. The SAIL developers currently use this approach so this is the one that has naturally been best tested internally.

# Installation

## 1. Installing from public PyPI repository

```bash
pip install "sail[all]"
```

_Note: you can add `--upgrade` to the command above to upgrade your installation to the latest version if you already have the SAIL installed_

(Optional) If you'd like to use jupyter notebooks:

```bash
pip install jupyter
# MAC USERS, if this fails try
# `conda install jupyter` instead if you're using anaconda or miniconda
```

_Note: if errors occur in the above steps along with Warning messages about a newer version of pip - you may need to upgrade your pip version:_

```bash
pip install --upgrade pip
```

## 2. Installing from our github.com release page

Download a release from our [github release page](https://github.ibm.com/ibm/sail/releases) and then install it directly with pip. For example (your version might be different):

```bash
pip install "sail-0.3.1.zip[all]"
```

**From there follow the same steps following the `pip install` in option one above.**

## 3. Installing from source code

If you want to use the latest development code, install from the repository. First clone the SAIL repository.

```bash
git clone https://github.com/IBM/sail.git
cd sail
pip install -e ".[OPTION]"
```

Supported `OPTION` include:

- tensorflow
- tensorflow_arm64
- pytorch
- river
- ray
- dev
- tests
- examples : to run notebooks and examples
- all : all of the above
- all_arm64 : Apple ARM64 version all of the above

Sail has an additional dependency on Scikit-Multiflow which can be installed as follows:

```sh
pip install scikit-multiflow==0.5.3
```
