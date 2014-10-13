### Branch
https://github.com/bhushana/contrail-test/

We need to tun fab setup_test_env from 

https://github.com/bhushana/contrail-fabric-utils/

To run tests , we have a shell script as below

```run_tests.sh```

To run sanity tests in parallel

```./run_tests.sh -s -m -U ```
  * -s : sanity
*   -m : send mail
*   -U : upload results 

run_tests.sh options
```
root@nodea11:~/home/sandipd/testr_bhushana_fork/contrail-test# ./run_tests.sh --help
Usage: ./run_tests.sh [OPTION]...
Run Contrail test suite

  * -V, --virtual-env        Always use virtualenv.  Install automatically if not present
*   -N, --no-virtual-env     Don't use virtualenv.  Run tests in local environment
*   -n, --no-site-packages   Isolate the virtualenv from the global Python environment
*   -f, --force              Force a clean re-build of the virtual environment. Useful when dependencies have been added.
*   -u, --update             Update the virtual environment with any newer package versions
*   -U, --upload             Upload test logs
*   -s, --sanity             Only run sanity tests
*   -t, --serial             Run testr serially
*   -C, --config             Config file location
*   -h, --help               Print this usage message
*   -d, --debug              Run tests with testtools instead of testr. This allows you to use PDB
*   -l, --logging            Enable logging
*   -L, --logging-config     Logging config file location.  Default is logging.conf
*   -r, --result-xml         Path of Junitxml report to be generated
*   -m, --send-mail          Send the report at the end
*   -F, --features           Only run tests from features listed
*   -T, --tags               Only run tests taged with tags
*   -- [TESTROPTIONS]        After the first '--' you can pass arbitrary arguments to tester
```
Test logs will be saved at contrail-tests/logs directory.
There will be multiple logs directory , one log file per test class ran
