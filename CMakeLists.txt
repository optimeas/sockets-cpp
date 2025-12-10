project(sockets-cpp)

add_compile_definitions(FMT_SUPPORT=1)

set(HEADERS
    include/sockets-cpp/AddrLookup.h
    include/sockets-cpp/SocketCommon.h
    include/sockets-cpp/SocketCore.h
    include/sockets-cpp/TcpClient.h
    include/sockets-cpp/TcpServer.h
    include/sockets-cpp/UdpSocket.h
)

set(SOURCES
)

add_library(${PROJECT_NAME} STATIC ${SOURCES} ${HEADERS})

# fix: CMake Error: CMake can not determine linker language for target: optimeas-ipc-ids
set_target_properties(${PROJECT_NAME} PROPERTIES LINKER_LANGUAGE CXX)

target_include_directories(${PROJECT_NAME}
    PUBLIC include
    PRIVATE .                 # "dot" is redundant, because local headers are always available in C/C++.
)
