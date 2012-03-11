The TrainRunner command line has several options:

TrainRunner copyright (c) 2012 RemObjects Software
TrainRunner.exe <script.js> [options]
  -o, --options=VALUE        Override the ini file with the global options
  -d, --debug                Show debugging messages
  -w, --warning              Show warning messages
  -i, --hint                 Show hint messages
  -m, --message              Show info messages
  -h, -?, --help             show help
  -v, --var=name:value       Defines global vars; sets name=value; multiple
                               allowed
  -x, --xml=VALUE            Write XML log to file
      --include=VALUE        Include a script
      --wait                 Wait for a key before finishing
      --dryrun               Do a script dry run (skips file/exec actions)
	  
	  
A dry run makes sure nothing ever gets written to disk. 