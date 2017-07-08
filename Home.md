Welcome to the python-project wiki!

第一项：
     ubuntu 下python多版本切换 
     例如：python2 ---> python3
          sudo update-alternatives --install /usr/bin/python python /usr/bin/python2 100
          sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 150
     切换回python2,执行下面
          sudo update-alternatives --config python
     