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


# samba user password
`pdbedit -P "maximum password age" -C -1`