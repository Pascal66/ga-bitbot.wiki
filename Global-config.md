"SHARED_SECTION" : 1
"max_length" : 100000

Defines how many historic periods are used for the analysis. 1 period ~= 1 min

"enable_flash_crash_protection" : 1

Enable/Disable flash crash protection

Flash crash protection is triggered when a stop loss order is triggered while the volatility is in the fourth quartile (most volatile). In this case the sell order is canceled and instead the order's max_hold is set to expire after the defined flash_crash_protection_delay.

"flash_crash_protection_delay" : 240

Defines how long a stop loss sell order is to be halted (minutes)

"price_format" : "%.5f" (in repo / will be included in version 0.3)

Sets the decimal precision for prices within the system.

Example:

"%.5f" = $0.00000

"%.2f" = $0.00

"GTS_SECTION" : 1
"load_throttle" : 1

Enable CPU load throttling.

"load_throttle_sleep_interval" : 0.15

Load throttling interval (seconds) between testing each gene.

"calibrate" : 1

Automatic population size calibration. Will resize the population to be tested within the defined cycle time.

"cycle_time" : 60

Time in seconds the calibration routine will target to test the entire population.

"min_cycle_time" : 40

Minimum cycle time (seconds)

"cycle_time_step" : 2

Cycle time step size. Set to zero to disable variable cycle times.

"pid_update_rate" : 15

The rate at which gts will send the watchdog keep alive message to the gene server.

"BCBOOKIE_SECTION" : 1
"monitor_mode" : 0

0 = Enables full functionality (bid & ask) 1 = Disables the generation of bid orders.

"bid_counter" : 0

the initial bid counter

"bid_counter_trip" : 1

number of cycles between each potential bid. Once tripped will reset to zero

"order_qty" : 1.0

Ask order size

"commit_pct_to_target" : 0.75

The percentage to target which pending sell orders much reach before sell orders goes active

"sleep_state_seconds" : 60

sleep delay between cycles

"buy_order_wait" : 90

time in seconds a buy order will remain active

"min_bid_price" : 1.0

Minimum buy price per BTC in dollars.

"max_bid_price" : 20.00

Maximum buy price per BTC in dollars

"enable_underbids" : 1

Enable/disable underbid orders.

Enabling underbid orders will generate multiple bid orders below the target price at an increasing discount with increasing qtys. Target sell prices remain at the initial bid order price.

Here's an example:

buy: order confirmed : 1.00000000 BTC @ $4.58000 < - original order

buy: order confirmed : 2.00000000 BTC @ $4.54000 < - start of underbid orders

buy: order confirmed : 4.00000000 BTC @ $4.51000

buy: order confirmed : 6.00000000 BTC @ $4.47000

buy: order confirmed : 8.00000000 BTC @ $4.43000

"enable_text_messaging":1

Enable / disable Amazon AWS SNS

"REPORTGEN_SECTION" : 1
"chart_zoom_periods" : 1500

Number of historic periods to chart for the 'zoom' chart

"chart_now_periods" : 200

Number of historic periods to chart for the 'now' chart

"win_loss_gate_pct" : 0.80

The win loss threshold required before the target price result may enter live trading.

"GAL_SECTION" : 1 (in repo / will be included in version 0.3)
"WATCHDOG_TIMEOUT" : 60

Timeout in seconds for monitored processes to send a keep alive message

"MONITORED_PROCESS_LAUNCH_TIMEOUT" : 20

Timeout in seconds for launching new processes

"GENE_SERVER_STDERR_FILE" : "./report/gene_server_error_log.txt"

"BCFEED_STDERR_FILE" : "/dev/null"

"WC_SERVER_STDERR_FILE" : "/dev/null"

"REPORT_GEN_STDERR_FILE" : "/dev/null"

"GTS_STDERR_FILE" : "./report/gts_error_log.txt"

Error log file paths. Redirecting to /dev/null will not capture any data (works cross-platform)

Finally
"config_loaded" : 1

Flag used by scripts to detect if external configuration loaded successfully.