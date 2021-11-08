# Prerequisites
1. Python 3.7 or greater, 64-bit version - https://www.python.org/downloads/
1. The latest version of pip. Included as a default option with Python installation.


# Installation of python module
From command line, run:
> pip install git+https://github.com/USEPA/flowsa#egg=flowsa

Or to install a specific version, run
> pip install git+https://github.com/USEPA/flowsa.git@vX.X.X#egg=flowsa

where 'vX.X.X' is the version you wish to use under [Releases](https://github.com/USEPA/flowsa/releases).

You can test the installation by opening a Python console and entering
> import flowsa

If no error is returned, the libraries are installed.

# Example Code
Example code is found in the [examples](https://github.com/USEPA/flowsa/tree/master/examples) folder.

See [model.earth](https://model.earth/localsite/info/data/) for example code loading, subsetting, and saving Bureau of Labor Statistics County Industry Data.

## Reading Parquet Files
FlowByActivity.py and FlowBySector.py generate parquet files. In python, use pandas to read the parquet file and save in another format. \
\
Example to save as a csv:

`import pandas` \
`# load the parquet` \
`df = pd.read_parquet(file_name)` \
`# maintain leading 0s in location col` \
`df.Location = df.Location.apply('="{}"'.format)` \
`# save output to csv with a user defined output_path`\
`df.to_csv(output_path + '_' + file_name + ".csv", index=False)` 

\
See this [stackoverflow post](https://stackoverflow.com/questions/49367372/gui-tools-for-viewing-editing-apache-parquet) for a discussion on GUI tools for viewing parquets.

# FLOWSA Development in PyCharm
FLOWSA is developed using PyCharm on Windows, and instructions are provided for working with it in that environment.

## Prerequisites for working from the latest code in master branch
1. [Python 3.7](https://www.python.org/downloads/) or greater, 64-bit version
1. [PyCharm](https://www.jetbrains.com/pycharm/)
1. [git](https://git-scm.com/)
1. The latest version of pip, included as a default option with Python installation.
1. The packages specified in [setup.py](https://github.com/USEPA/flowsa/blob/master/setup.py)

## Working with flowsa in PyCharm
1. [Fork](https://guides.github.com/activities/forking/) the repository
1. Open PyCharm, close all existing projects
1. Select 'Check out from Version Control'.
1. Copy and paste the git URL from the repository [homepage](https://github.com/USEPA/flowsa) for your forked repository into the 'URL' field. It is available by clicking on 'Clone' on that page and copying the URL. Putting in the URL should auto-populate the 'Directory' field. Click 'Clone'.
1. Open the project. You will be warned if missing any dependencies. Install those and restart.
1. Once back in, you should be able to open any .py file and run code line by line with
`Shift+Ctrl+E`
