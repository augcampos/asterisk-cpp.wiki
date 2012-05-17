**[Dependencies]**

    sudo apt-get install liblog4cplus-dev libssl-dev libboost-thread-dev libboost-regex-dev

**[Example 1]**

    //TesteCpp.cpp
    #include <iostream>
    #include "asteriskcpp/utils/LogHandler.h"
    #include "asteriskcpp/manager/ManagerConnection.h"
    
    using namespace asteriskcpp;
    void eventCallback(ManagerEvent* me) {
        std::cout << std::endl << "TEST:EVENT" << me->toLog() << std::endl;
    } 

    int main() {
        ManagerConnection mc;
        mc.addEventCallback(&eventCallback); // add event listener
        if (mc.connect("192.168.1.6")) {
            if (mc.login("admin", "zzz")) {
                mc.logoff();
            }
        }
        mc.disconnect();
        return (0);
     }

**[Linker options]**

    g++ -c TesteCpp.cpp -I.
    g++  -o "TT"  ./TesteCpp.o  ./libasterisk-cpp.so -lboost_thread -lboost_date_time -lboost_regex -llog4cplus -lssl