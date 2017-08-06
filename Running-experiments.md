# Running experiments

After you've made sure that everything is up to date (I made changes to all repos recently) you can try running online evolve yourself. This should now be as simple as 

<pre>
. .venv/bin/activate
cd tol/scripts/online-evolve
</pre>

and from there running (with venv enabled) 

<pre>
(venv) python start.py --help
</pre>

Running with --help gives you all the possible configuration options. You can specify those via the command line, or instead run

<pre>
(venv) python start.py @input_file.conf
</pre>

specifying all the options in that input file. Example input files are in @scripts/online-evolve/input@.
You could also check out the parameter search script I've been using, which is in @scripts/online-evolve/param_search.py@.