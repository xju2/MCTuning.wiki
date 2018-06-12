Following are the bash commands

### submit the jobs
```bash
submit.py job.json
```
### process the results
Once the jobs are finished, the results are saved in the directory of _submit_. 
```
tar czf bak_submit_v1.tar.gz submit
cd submit
mergeYoda.sh
cd ..
tune.sh
```