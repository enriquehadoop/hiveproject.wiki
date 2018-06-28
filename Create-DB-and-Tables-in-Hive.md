--create database;
	create database tvshows;

--use database tvshows	Use tvshows;
--create tables join2_genchan*;
	hive> create table join2_genchan_a(tvshow string,channel string)
    > row format delimited
    > fields terminated by ','
    > stored as textfile;


hive> create table join2_genchan_b(tvshow string,channel string)
     row format delimited
     fields terminated by ','
     stored as textfile;

hive> create table join2_genchan_c(tvshow string,channel string)
    row format delimited
    fields terminated by ','
     stored as textfile;


--Make sure we have data in our local system;	 [training@hadoop final]$ ls
join2_genchanA.txt  join2_genchanC.txt  join2_gennumB.txt
join2_genchanB.txt  join2_gennumA.txt   join2_gennumC.txt

#transfer them to hdfs
[training@hadoop ~]$ hadoop fs -put join2_genchanA.txt /user/hive/warehouse/tvshows.db/join2_genchan_a
[training@hadoop ~]$ hadoop fs -put join2_genchanB.txt /user/hive/warehouse/tvshows.db/join2_genchan_b
[training@hadoop ~]$ hadoop fs -put join2_genchanC.txt /user/hive/warehouse/tvshows.db/join2_genchan_c

--create tables join2_gennum*;
	create table join2_gennum_A(tvshow string, viewers bigint)
     row format delimited                                      
     fields terminated by ','                                  
    stored as textfile; 

create table join2_gennum_B(tvshow string, viewers bigint)
     row format delimited                                      
     fields terminated by ','                                  
    stored as textfile;  


create table join2_gennum_C(tvshow string, viewers bigint)
     row format delimited                                      
     fields terminated by ','                                  
    stored as textfile;
--Transfering data to HDFS	[training@hadoop ~]$ hadoop fs -put join2_gennumA.txt /user/hive/warehouse/tvshows.db/join2_gennum_a
[training@hadoop ~]$ hadoop fs -put join2_gennumB.txt /user/hive/warehouse/tvshows.db/join2_gennum_b
[training@hadoop ~]$ hadoop fs -put join2_gennumC.txt /user/hive/warehouse/tvshows.db/join2_gennum_c


