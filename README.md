# itp-tower
Code for paper and artifact submission to ITP 2027 based on the tower library and its applications.

## Repo contents

For Damien and Yannick: The repo currently contains the old cpp draft paper and
data collection scripts. All prose is human-written. 


## AI Use 
I used an AI agent to build the `tex` compilation pipeline and to extend my data
collection script `collect-data.py` with more features. To sanity check data
collection, I wrote `test_counting.v`, whose skeleton was made with AI over
which I manually wrote all the tests. You can validate the tests yourself with
The script caught several initial bugs that both I and the agent had introduced. 

## Data collection

Run scripts from `data-collection/` to reproduce the numbers and figures in the
paper.

```
./test_counting.py          # sanity check the counting functions against test_counting.v

./collect-data.py           # measure; CSVs land in data-collection/

./collect-data.py --emit    # measure, validate, write paper/data/numbers.tex

./run-probes.sh             # compile probes.v against the library
```

`collect-data.py --help` lists the fancy optional flags and what they do
(`--buildtime`, `--library`, `--emit-only`).
