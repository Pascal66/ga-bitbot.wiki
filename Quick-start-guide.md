Quick Start Guide

Introduction
ga-bitbot is a distributed genetic algorithm tuned trading system for Bitcoin which includes market data collection, gene client/server, reporting tool, and automated trading.

The intention of this project is to create a high frequency capable trade platform for the bitcoin p2p currency. Please note that this is a highly experimental project. The intention isn't to provide a profitable system 'out of the box', rather the goal is to provide a framework which can be reconfigured to optimize a users unique trade strategy.

Note that it will take a considerable amount of time for the system to search and populate the gene database with good solutions. Genetic algorithms are evolutionary; The strategies will evolve over time to converge on a good solution. In order to mitigate the long startup time, the system periodically saves the gene database to reduce the initial search times when the system is restarted.

If you don't already know what bitcoin visit http://bitcoin.org/ for more information.

This system is programmed for python version 2.7 and has been tested on Linux, OSX & Windows. It will not work on python 3.x. You can download python here: http://www.python.org

PYPY (Optional but highly recommended)
For increased performance (~250% faster), use the pypy JIT interpreter. I recommend the nightly builds as there are bugs with the latest released version.

Nightly builds of pypy can be found here: http://buildbot.pypy.org/nightly/trunk/

OpenCL (Optional)
Experimental - currently not in a working state

This project also contains an optional OpenCL implementation which will utilize available host GPU resources for highly task parallelized computing ([HPC).

In addition to a base python installation the required packages are required:

For AMD/ATI based systems (Intel/NVIDIA systems are untested) the accelerated parallel processing SDK may be required: http://developer.amd.com/sdks/amdappsdk/pages/default.aspx

newer drivers include opencl implementations so this step may not be required.

Access the Catalyst Control Panel and disable both VPU recover and the watchdog timer:

Select Advanced > Graphics Settings > VPU Recover
Unclick Enable VPU Recover
The following packages are required regardless:

http://www.lfd.uci.edu/~gohlke/pythonlibs/#base

http://www.lfd.uci.edu/~gohlke/pythonlibs/#numpy

http://www.lfd.uci.edu/~gohlke/pythonlibs/#pyopencl

As far as performance is concerned: python < pypy < OpenCL

Overview
ga-bitbot is a system comprised of many scripts which work together. This guide explains how to configure the system, what each component does and how to use them.

System launcher:

gal.py - ga launcher/monitor is the preferred way to start the system. It synchronizes the historical bit coin data, launches the gene_server, web based client, reporting script, bit coin data feed, and launches/monitors the each instance of the local gts scripts. It basically launches everything except for bcbookie (live trading)
System components (no need to run directly):

bcfeed.py - connects to the http://bitcoincharts.com/ telnet interface to collect market trade data
gene_server.py - implements an XMLRPC server which clients use to store/retrieve genetic data
gene_server_config.py - contains the IP and port configuration for the XMLRPC server
genetic.py - generic genetic algorithm implementation. This module is used by other scripts and isn't meant to be run directly.
bct.py - the default trade simulator - implements the trade strategy framework
gts.py - genetic trade system client used to score genes. Requires a gene_server to be running.
report_gen.py - generates the html reports (charting) for the trade system and finds target buy/sell orders. Requires a gene_server and gts instances running, one for each quartile (see below for what this means).
wc_server - web based client for system monitoring and viewing reports. Open your browser to your local ip address using port 8080 to view. Example: 192.168.0.100:8080
Live automated trading (Requires PyCrypto python module installation. Currently under development - use at your own risk!!):

encrypt_api_key.py - this script creates an encrypted file containing your API key/secret key (generated on the MtGox website) to enable automated trading using the MtGox HMAC API authentication method. The local decryption password is salted and hashed (SHA512) to prevent dictionary attacks by an attacker in the case of a compromised filesystem.
bcbookie.py - implements a http://www.mtgox.com trading bot for live automated trading. Requires a gene_server and gts instances running, one for each quartile (see below for what this means).
Experimental code (not currently used in the system):

mgws.py - connects to the mtgox.com websocket interface to collect market trade data (in development currently not used for anything)
ocl_gts.py - OpenCL implementation of gts.py. Executes the fitness function provided by gkernel.cl
Extra components (optional):

encrypt_aws_key.py - this script creates an encrypted file containing your Amazon AWS API key/secret key (generated on Amazons website). This will allow bcbookie to send messages (sms,email,etc - configured through Amazon AWS) to you in realtime as orders are completed. The local decryption password is salted and hashed (SHA512) to prevent dictionary attacks by an attacker in the case of a compromised filesystem. The messaging service can be enabled/disabled in the global_config.json file.
Configuration
See GlobalConfig for details regarding global_config.json

Before you use the system you will need to:

Configure the port the gene server will listen on and set your IP (IP only needed if you want to provide access to the gene server to other computers on a LAN or WAN). (see gene_server_config.py)
The system defaults to 127.0.0.1 (localhost) on port 9854 and so will only be available on your local machine. If you want to use multiple machines you must change the setting to the LAN or WAN IP.

MtGox:

Before the automated trade script (bcbookie) can be used, an advanced API HMAC access key/secret must be generated here: https://mtgox.com/users/settings?page=api

Scroll to the bottom of the page to the 'Advanced API key creation', enter a name for the key and click the create key button. Once the key is created make sure to grant the key 'trade' and 'info' access.

Once the API key is created, run the encrypt_api_key script and follow the directions to generate a local encrypted copy of the API key data. This file will be used to enable automated trading.

Amazon AWS SNS: To use the Amazon AWS simple notification service you will need to sign up for an account here: http://aws.amazon.com/sns/

(The first 1,000 Amazon SNS Email/Email-JSON Notifications per month are free, with SMS I believe you get the first 100 text messages per month for free -- but check first!)

First you will need to generate security credentials. Click on your account name in the upper right hand corner and select 'Security Credentials'. Once the page loads, scroll down to 'Access Credentials' and click 'Create a New Access Key'. Once created save the access key and secret key for the last step.

Once an account is created and you have generated the security credentials you will need to create a new topic. To do this log into the AWS Management Console go to the SNS tab and click on 'Create a new topic'. You will also need to create a subscription to the topic. The subscription is where you define the protocol(s) and contact information (cell phone,email address,etc.) to receive the notifications.

With your security credentials and newly created topic ARN (It will look something like this: arn:aws:sns:us-east-1:123451234567:bcbookie) launch encrypt_aws_key.py and enter the information as it's requested.

Finally, to enable text messaging by editing the global_config.json file and set 'enable_text_messaging' to 1.

If enabled, bcbookie will send a message upon startup and whenever a bid or ask order completes.

Utilities
bcfeed_synch

This script is used to bootstrap the system with the latest historic price data.

The old way of using it: This script takes a datafeed downloaded from http://bitcoincharts.com/ (see http://bitcoincharts.com/about/markets-api/ ) and converts the data to a 1min weighted average format. Be sure to name the downloaded file 'download_mtgoxUSD.csv' prior to running the script!

The script is setup for the mtgox data naming convention but any data feed can be processed - just be sure to rename the output file correctly!

After running the script you must then manually copy the output to the datafeed folder and overwrite the previous version.

The new way: Add a -d argument when running the script and it will automatically download the mtgox USD historic data, process the information and move the result into the datafeed folder. Open a command shell and type: python bcfeed_synch.py -d

Here's the direct link to download all historic mtgoxUSD trades: http://bitcoincharts.com/t/trades.csv?symbol=mtgoxUSD&start=0

If your not using the system launcher (gal.py) or if you are developing your own system, in order to maintain the latest dataset run bcfeed.py located in the main project folder. This script connects to the bitcoincharts telnet interface to receive and store the latest (live) trade data. To prevent gaps in the dataset, only run bcfeed.py after running bcfeed_synch.

Quick Start
The use of pypy is highly recommended for increased performance. See the introduction for direction on how to install pypy.

When installing pypy on windows the executable should be renamed pypy or on posix systems create a symbolic link to the executable named pypy. For the really lazy just download the nightly pypy build and extract the archive into the same folder as ga-bitbot; Be sure to rename the executable to pypy.

Automated System Launch (Requires PYPY)

Open a terminal and type: python gal.py
Manual System Launch

Optional: see the instructions in the utilities section above to download the latest bitcoin market data. Otherwise the system will run with the supplied non-current historic data.
Optional: To maintain an active dataset, after the data is bootstrapped from step one, start the data feed script by opening a command shell within the project folder and type: python bcfeed.py
Open a command shell and navigate to the project folder then start the gene server by typing: python gene_server.py
Open an additional shells as needed to execute each of the following scripts
Start the gts scripts by typing the following (if not using pypy substitute with 'python' below):
pypy gts.py 1 y v
pypy gts.py 2 y v
pypy gts.py 3 y v
pypy gts.py 4 y v
To run the OpenCL implementation substitute 'python' for 'pypy' and 'ocl_gts.py' for 'gts.py'
At least four instances of gts.py need to be running, one for each quartile (see the components section for an explanation of what this means), in order for the reporting script to work. Start the reporting script by typing: pypy report_gen.py
The first argument to gts.py tells the script which quartile to test.

The second argument (y/n) tells the script to periodically download the best of the best genes from the gene server and retest. If set to y the script will constantly retest the best genes available from the server and use them as seed stock for mated/mutated genes. If set to n the script will begin with a random population in order to find a new local optima to be submitted as a best of the best gene to the server. Once a new local optima is found, the process repeats with a new random population.

The third option 'v' tells the script to run in verbose mode which will display the genes as they are being tested. Note that on windows you'll want to adjust the terminal width to about 140 characters wide so the data will fit on one line. This lets you see what's going on under the hood as the genes evolve. Verbose mode is optional.

Each gts script is an independent worker, you can run as many instances as you wish. Ideally you can run as many as your machine has cores available. At a minimum you'll want to run a set (quartiles 1-4) of gts scripts in best of the best mode (second argument set to y). Any additional instances should be run in standard search mode (second argument set to n).

The processing load of the gene_server and bcfeed scripts is negligible.

You can view the constantly updated GA reports by entering the report folder and opening one of the html files in your browser. The files with the 'latest' suffix only contain the tail end of the market data which greatly reduces the file sizes (the full reports will be very large and can cause loading problems for your browser!!).

At this point the GA is optimizing the trade strategies and reporting data, but trade automation is not yet running... documentation of this final step is coming soon ;)

Components
gts.py

This is the glue script which configures the trade system (bct) from the gene pool, feeds the historic data through the system, collects the score (fitness function built into bct) and sends the high scoring genes to the gene_server.

The command line arguments are:

quartile (1-4)
best of the best population (y/n) If set to Y, This seeds the gene pool population from the high scoring genes retrieved from the gene server
verbose (v) This optional argument tells the script to display each gene as it's tested along with the high score and current score
quartiles in bct

The system is actually optimizing four trade strategies in parallel. The historic data is preprocessed and split into volatility quartiles using a modified average true pct range indicator:

http://stockcharts.com/school/doku.php?id=chart_school:technical_indicators:average_true_range_atr

This isn't backtest cheating but rather simply analyzing the historic data to define the quartile boundaries used in the trade system. These boundaries are constantly recalculated as new price data is collected which will effect the scores of previously calculated genes. This is also why the gene_server maintains a best of the best population - for retesting genes over time, and also why the gene_server has a moving window for reporting current high scores.

Comment by alessand...@gmail.com, Sep 17, 2011
Could you please provide a step guide in how to use this? I'm interested in genetic algorithm, and i can launch the gene server and gts, but i can't understand what's happening.. How should i provide data? (automatic or manual) How should i interpret gts output?

Tnx

Comment by project member brian.mo...@gmail.com, Sep 28, 2011
The wiki has been updated and should address the questions asked in the previous comment. It's still pretty vague on the details, more detailed descriptions of the inner workings will be coming soon!

Comment by alessand...@gmail.com, Sep 29, 2011
Yes, now it's much more clear!

Comment by oliver.f...@googlemail.com, Jan 8, 2012
wow. thanks man. iam testing out a few ways with this.

Comment by edmir...@gmail.com, Feb 2, 2013
Looks like a good trading bot, is there any kind of trackrecord? Before installing the whole thing it is a must to know, unless some 'papertrading' can be done but that is out of reach of course.

Comment by purge...@gmail.com, Feb 5, 2013
As far as I got it, setting monitor_mode to 1 in config/global_config.json should enable you to run the ga-bitbot as a simulation, without any trades actually being performed. Please, be advised that I may have misunderstood the option and use caution when testing.

Comment by project member brian.mo...@gmail.com, Feb 12, 2013
With monitor_mode set to 1, trading is simply disabled. The implementation of monitor mode to simulate trading is still pending.

Comment by bryanand...@gmail.com, Feb 18, 2013
Eagerly watching this

Comment by il...@blekos.com, Mar 21, 2013
anyone had success with it?

Comment by patrick....@gmail.com, Mar 21, 2013
I will be trying it out in the next few days. I think trade simulation would be a huge featurebtw

Comment by jhan...@ztelco.com, Mar 24, 2013
no matter what I do when I run the bcbookie.py it just spams

get_price: client error..retrying @ Sun Mar 24 02:42:06 2013 get_price: client error..retrying @ Sun Mar 24 02:42:16 2013 get_price: client error..retrying @ Sun Mar 24 02:42:16 2013 get_price: client error..retrying @ Sun Mar 24 02:42:16 2013 get_price: client error..retrying @ Sun Mar 24 02:42:16 2013 get_price: client error..retrying @ Sun Mar 24 02:42:17 2013 get_price: client error..retrying @ Sun Mar 24 02:42:17 2013 get_price: client error..retrying @ Sun Mar 24 02:42:26 2013 get_price: client error..retrying @ Sun Mar 24 02:42:26 2013 get_price: client error..retrying @ Sun Mar 24 02:42:26 2013 get_price: client error..retrying @ Sun Mar 24 02:42:27 2013 get_price: client error..retrying @ Sun Mar 24 02:42:27 2013 get_price: client error..retrying @ Sun Mar 24 02:42:27 2013

Is this a bug or am I doing anything wrong?

Comment by dodd...@gmail.com, Mar 25, 2013
I have the exact same error with bcbookie and I've been going nuts for days trying to figure out whats happening. Did I start trying to use this during an API change somewhere ?

Comment by kalmard@gmail.com, Mar 25, 2013
Possibly. I tried using the official mtgox mobile app today, and it couldn't download data because of some API version error.

BTW, are there any reports of this program actually making money? Just curious.

Comment by ledel...@gmail.com, Apr 4, 2013
Do you have documentation of the technical details? Did you come up with the algorithm(s) yourself, or is there a an academic paper or book I can look at? Of course I could read the source code but reading documentation would be much better.

Comment by l.alexan...@gmail.com, Nov 24, 2013
So guys, what's up? Everybody gone rich and stopped commenting if the algorithm is successful???