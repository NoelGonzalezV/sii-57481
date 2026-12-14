CMAKE_MINIMUM_REQUIRED(VERSION 3.10)
PROJECT (TENIS)

INCLUDE_DIRECTORIES(${PROJECT_SOURCE_DIR}/include)

SET(COMMON_SRCS1
    src/MundoServidor.cpp
    src/Esfera.cpp
    src/Plano.cpp
    src/Raqueta.cpp
    src/Vector2D.cpp
    src/Socket.cpp
)

SET(COMMON_SRCS2
    src/MundoCliente.cpp
    src/Esfera.cpp
    src/Plano.cpp
    src/Raqueta.cpp
    src/Vector2D.cpp
    src/Socket.cpp
)

ADD_EXECUTABLE(logger src/logger.cpp)
ADD_EXECUTABLE(bot src/bot.cpp)
ADD_EXECUTABLE(servidor src/servidor.cpp ${COMMON_SRCS1})
ADD_EXECUTABLE(cliente src/cliente.cpp ${COMMON_SRCS2})

TARGET_LINK_LIBRARIES(servidor glut GL GLU pthread)
TARGET_LINK_LIBRARIES(cliente glut GL GLU pthread)
