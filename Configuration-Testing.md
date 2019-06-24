**(New in v1.3.3 release)**

Once you have define all configuration settings (for wetlab and drylab), is time to check if it is working.
### Configuration testing for wetlab

To verify the settings on **wetlab** type on your navigator the following address:

http://http://localhost/wetlab/configurationTest/

The following text is showed, describing the scope of testing for wetlab app.


<img alt="start_basic_test_wetlab" src="assets/general_iSkyLIMS/start_basic_test_wetlab.png" width="60%"/>

Click on the submit button to start the test execution.

Once the test is performed the page result is showed.


Check that all tests were successfully “OK”, by checking the tag icon.
<img alt="test_basic_wetlab_result" src="assets/general_iSkyLIMS/test_basic_wetlab_result.png" width="60%"/>
 

If all the basic test cases are OK the page will allow to run the tests for:

- 	NextSeq Run
- 	MiSeq Run
 

Click of the “Run NextSeq Test” button to start the testing
<img alt="start_nextseq_test" src="assets/general_iSkyLIMS/start_nextseq_test.png" width="60%"/>

Note that it will take some time until all tests are completed.

After tests are done the following page is displayed.
<img alt="test_next-seq_result" src="assets/general_iSkyLIMS/test_next-seq_result.png" width="60%"/>
Check that all tests are OK.

Now click on the “Run MiSeq Test” button to start the tests for miSeq runs.
<img alt="start_test_miseq" src="assets/general_iSkyLIMS/start_test_miseq.png" width="60%"/>
Check that all tests are OK.

### Drylab configuration test
Open a navigator and write the following url

http://localhost:8001/drylab/configurationTest

You should see the following figure.

<img alt="start_basic_test_drylab" src="assets/general_iSkyLIMS/start_basic_test_drylab.png" width="60%"/>

Click on the submit button to start the test execution.

Once the test is performed the page result is showed.
<img alt="test_drylab_results" src="assets/general_iSkyLIMS/test_drylab_results.png" width="60%"/>