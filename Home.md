Welcome to the htmengine-traffic-tutorial wiki!

Setting up an ubuntu 16.4 VM
- [ ] Install ubunto
- [ ] Install build essentials

     sudo apt-get install build-essential -y
- [ ] Install git 

     sudo apt-get install git -y

- [ ] Install mysql 

     sudo apt-get install mysql-server

     sudo apt-get install libmysqlclient-dev

- [ ] install rabbitmq

     sudo apt-get install rabbitmq-server 

- [ ] install python dev

      sudo apt-get install python-dev

- [ ] install pip

      curl https://bootstrap.pypa.io/get-pip.py | sudo python
- [ ] install yaml dev
     sudo apt-get install libyaml-dev libpython2.7-dev -y

- [ ] install supervisor

      sudo apt-get install supervisor

- [ ] clone [GitHub][https://github.com/numenta/numenta-apps]
 
    git clone https://github.com/numenta/numenta-apps

- [ ]  install htmengine

CHECK do i need export APPLICATION_CONFIG_PATH=~/htmengine-traffic-tutorial/python-engine/conf/ ??

    cd numenta-apps/nta.utils/
    python setup.py develop --user
    cd ../htmengine/
    python setup.py develop --user

All the steps works fine apart from the htmengine install
it gives [[This Output]]

13/6/16 i found this link useful https://github.com/numenta/nupic/pull/2718/files
simply build capnproto from it's source code, i found a compiler error when i was building, but fixed it and the setup went on now failed in another step
[[PyYaml failure]] Fixed by adding this line
'apt-get install libyaml-dev libpython2.7-dev

