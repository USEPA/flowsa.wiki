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
