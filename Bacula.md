# tape status script
`
<pre>
# Check TAPE Status
# Gantner Christoph - 2014
#

STATUS=`ls -l /dev/disk/by-uuid/ | grep sdc1 | awk '{print $9}'`




RDX1="aae5bab8-b0cc-4bd5-b881-b4485862c848"
RDX2="cd061a9a-118d-497f-8c74-272dcf6fca75"
RDX3="650d811b-3813-46e5-8523-578276ab72b4"
RDX4="5e10654f-b52c-4a45-a08e-e1abf93c49ca"
RDX5="ccc4d855-1fb1-46cc-b64f-3759580605cc"


if test "$STATUS" == "$RDX1";
then
        echo -e "\033[1;32m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
        echo -e "\033[1;32m+TAPE :$STATUS  => RDX1 loaded                                           "
        echo -e "\033[1;32m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
else
        echo -e "\033[1;31m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
        echo -e "\033[1;31m+TAPE :$STATUS  => RDX1 not loaded                                       "
        echo -e "\033[1;31m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
fi

echo -e "\033[0;37m"


if test "$STATUS" == "$RDX2";
then
        echo -e "\033[1;32m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
        echo -e "\033[1;32m+TAPE :$STATUS => RDX2 loaded                                            "
        echo -e "\033[1;32m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
else
        echo -e "\033[1;31m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
        echo -e "\033[1;31m+TAPE :$STATUS => RDX2 not loaded                                        "
        echo -e "\033[1;31m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
fi

echo -e "\033[0;37m"


if test "$STATUS" == "$RDX3";
then
        echo -e "\033[1;32m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
        echo -e "\033[1;32m+TAPE :$STATUS => RDX3 loaded                                            "
        echo -e "\033[1;32m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
else
        echo -e "\033[1;31m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
        echo -e "\033[1;31m+TAPE :$STATUS => RDX3 not loaded                                        "
        echo -e "\033[1;31m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
fi

echo -e "\033[0;37m"


if test "$STATUS" == "$RDX4";
then
        echo -e "\033[1;32m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
        echo -e "\033[1;32m+TAPE :$STATUS => RDX4 loaded                                            "
        echo -e "\033[1;32m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
else
        echo -e "\033[1;31m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
        echo -e "\033[1;31m+TAPE :$STATUS => RDX4 not loaded                                        "
        echo -e "\033[1;31m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
fi

echo -e "\033[0;37m"


if test "$STATUS" == "$RDX5";
then
        echo -e "\033[1;32m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
        echo -e "\033[1;32m+TAPE :$STATUS => RDX5 loaded                                            "
        echo -e "\033[1;32m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
else
        echo -e "\033[1;31m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
        echo -e "\033[1;31m+TAPE :$STATUS => RDX5 not laoded                                        "
        echo -e "\033[1;31m++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++"
fi

echo -e "\033[0;37m"

</pre>
`


# update.sh

`
<pre>
#!/bin/sh
#
# Update all volumes from defined POOL from CATALOG
# Set Volume Status to Append
# Gantner Christoph 2013-10-03


#pooll=DailyINC
#pooll=WeeklyFULL
#pooll=MonthlyFULL
#pooll=YearlyFULL

#list=`echo 'list volumes pool=MonthlyFULL'| bconsole | awk '{print $4}'`
list=`echo 'list volumes pool=DailyINC'| bconsole |grep Error | awk '{print $4}'`


for vol in $list; do
#  echo "update volume=$vol pool=DailyINC volstatus=Append"
  echo "purge volume=$vol pool=DailyINC"
#  echo "update volume=$vol pool=DailyINC actiononpurge=Truncate"
done | bconsole
</pre>
`

# del-vol.sh

`
<pre>
#!/bin/sh
#
# Delete all volumes from defined POOL from CATALOG
#
# Gantner Christoph 2013-10-03


list=`echo 'list volumes pool=WeeklyFULL'| bconsole | awk '{print $4}'`

for vol in $list; do
  echo "delete volume=$vol yes"
done | bconsole

</pre>
`

# kill all running bacula jobs
`
<pre>
#!/bin/bash
jobIds=`echo 'status dir running' | bconsole | fgrep 'is waiting' | awk '{print $1}'`
for i in $jobIds
do
if [ -z `echo "$i" | grep '^[0-9]\+$'` ]
then
echo "Error: job ID $i is not a number!"
else
echo "Killing waiting Bacula job $i"
echo "cancel jobid=$i" | bconsole
fi
done
</pre>
`



# samba user password
`pdbedit -P "maximum password age" -C -1`