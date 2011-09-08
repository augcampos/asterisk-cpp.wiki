**[Example 1]**

    //TesteCpp.cpp
    #include <iostream>
    #include "asteriskcpp/utils/LogHandler.h"
    #include "asteriskcpp/manager/ManagerConnection.h"
    
    using namespace asteriskcpp;
    int main() {
        ManagerConnection mc;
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