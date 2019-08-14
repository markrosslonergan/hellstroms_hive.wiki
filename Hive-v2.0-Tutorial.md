(1) Choose a topology, Define your bdt_files 
(2) Choose all signal/background definitions
(3) Choose precuts, can use ./hive -o eff --file F to see their effect.
(4) Choose a number of BDT's to train, each with a background training file
(5) run ./hive -o vars to see the variables in action
(6) run ./hive -o datamc --stage 1 to see if datamc agree before training!
(6) ./hive -o train
(7) ./hive -o app
(8) ./hive -o datamc --response to see the response
(9) ./hive -o sig to help motivate a place to cut
(10) Place a cut, and run all plots to see ho