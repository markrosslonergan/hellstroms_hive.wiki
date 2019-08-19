0. Stage 0: Just Topological Selection [1 track, 2 showers...]
1. Stage 1: Topological + Pre-Selection Cuts   [This is what we train on]
2. Stage 2: Topological + Pre-Selection Cuts + 1st BDT.. 
3. Stage 3: Topological + Pre-Selection Cuts + 1st BDT + 2nd BDT 

For all below, dropping the implied `--xml MYXML.xml`

1.  Choose a topology, Define your bdt_files [Signal, Backgrounds] writing the XML 
2.  Choose all Signal/Background definitions [1g1p: Proton KE > 20 MeV]
3.  Choose Pre-cuts [XML] can use `./hive -o eff --file F` where F=0,1,2.. to see their effect one at a time. 
4.  Choose a number of BDT's to train, each with a background training file
5.  run `./hive -o vars` to see the variables in action [Separation power]
6.  run `./hive -o datamc --stage 1` to see if data-mc agree before training! 
7.  `./hive -o train  > log`,  train just 1st BDT `./hive -o train --bdt 0 >  log.1` .. 
8.  `./hive -o app` for all, `./hive -o app --bdt 0` for just 1st BDT, `./hive -o app --bdt 0 --file 2` just 1st BDT 3rd file. 
9.  ./hive -o datamc --response to see the Data-MC BDT Response's
10. Either choose a cut by eye, or `./hive -o sig` to help motivate a place to cut. 
11. Place a cut [adding it to the top of the XML] and run, `./hive -o datamc --stage 3` to see how it looks. 