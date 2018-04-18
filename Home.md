Welcome to the bk-cmdb wiki!
#!/bin/bash

dir=`pwd`
FILE=`cat ${dir}/ip2.txt`
for i  in ${FILE}
do
ip=$(echo "$i")
password=D@#cvb5998 
expect -c "

spawn /usr/bin/ssh-copy-id -i /root/.ssh/id_rsa.pub root@$ip 

    expect {

        \"*yes/no*\" {send \"yes\r\";exp_continue}

        \"*password*\" {send \"$password\r\";exp_continue}

        \"*password*\" {send \"$password\r\";}
}
expect eof"
done
     https://blog.csdn.net/dufufd/article/details/53508367                                                                                                                                                                