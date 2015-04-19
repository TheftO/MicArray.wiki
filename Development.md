#Structure#

Project is build on base of HARK - robot audition software. HARK was chosen because it provides tested realization of different sound processing algorithms and environment for building and running systems of predefined blocks.   

Project consists of five HARK network files:

1. beamforming.n - simultaneous processing with DS, WDS, Null and ISLE algorithms
2. beamforming_hrle_post.n - simultaneous processing with DS, WDS, Null and ISLE algorithms with postprocessing
3. bf_test_cmd.n - same as beamforming.n but for running from console
4. ghdss_test_cmd.n - processing with GHDSS algorithm
5. tests_cmd.n - processing with GHDSS with postprocessing, for running from console

#Examples of main loops:#

##Beamforming.n##

![](http://i62.tinypic.com/o735l0.png)

##Bf_test_cmd.n##

![](http://i60.tinypic.com/xfcgi1.png)

##Ghdss_test_cmd.n##

![](http://i58.tinypic.com/1sdsw2.png)

Main loops of tests_cmd.n and beamforming_hrle_post.n was not presented due to their size.

#Contacts#

Alexey Kozlyaev alex.kozliayev@gmail.com