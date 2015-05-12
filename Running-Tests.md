###Tests for an individual repo/service
Each repo is tested in isolation on [TravisCI](https://travis-ci.org).  To see how the tests are run, examine the yaml file that TravisCI uses for configuration:
>```
.travis.yml
```
 
###Manually running individual repo tests
For the **python based repos** running the tests requires only that **`tox`** is installed.  This will have already been done if you followed [this guide](https://confluence.gsc.wustl.edu/display/BIO/Setting+up+a+PTero+development+environment), otherwise:
>```
pip install tox
``` 
 
Then the tests can be run by invoking tox with no arguments:
>```
tox
```
 
For the **perl based ptero-perl-sdk repo**, running the tests requires **`plenv`** and **`carton`** be installed.  This can be done using a convenient shell script in the perl-sdk repo (linux specific):
>```
cd perl-sdk
./setup_plenv
```
 
To run the unit tests:
>```
carton exec prove -vrl t
```
 
###Perl SDK Integration tests
To run the integration tests, you first have to spin up a set of services to test against.
>```
cd services/workflow
tox -re dev
```
 
This will launch a set of PTero services and write logs to the active terminal.  To exit use **`<Ctrl-C>`**.  While the services are running in this terminal, in another terminal you can launch the perl-sdk integration tests:
>```
cd perl-sdk
PTERO_PERL_SDK_HOME=$PWD PTERO_WORKFLOW_SUBMIT_URL=http://localhost:7000/v1/workflows carton exec prove -vrl -I integration_tests integration_tests
```
 
These tests are automatically run by the apipe-ci Jenkins service [here](https://apipe-ci.gsc.wustl.edu/view/Ptero/job/ptero_perl_sdk_integration_tests/).
 
###Genome Integration tests
Changes to the Genome codebase are tested against the production PTero deployment.  The procedure is not yet fully specified.