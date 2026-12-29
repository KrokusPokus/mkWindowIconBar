cmake_minimum_required(VERSION 3.22)
project(mkWindowIconBar VERSION 1.0 LANGUAGES C CXX) # C: the generated Wayland protocol code

set(QT_MIN_VERSION "6.8.0")
set(KF6_MIN_VERSION "6.10.0")

set(CMAKE_CXX_STANDARD 20)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(ECM ${KF6_MIN_VERSION} REQUIRED NO_MODULE)
set(CMAKE_MODULE_PATH ${ECM_MODULE_PATH})

include(KDEInstallDirs)
include(KDECMakeSettings)
include(KDECompilerSettings NO_POLICY_SCOPE)
include(ECMQmlModule)

# NDEBUG for every build type except Debug, including None (package builds)
add_compile_definitions($<$<NOT:$<CONFIG:Debug>>:NDEBUG>)

find_package(Qt6 ${QT_MIN_VERSION} CONFIG REQUIRED COMPONENTS Core Gui Qml Quick Concurrent WaylandClient)
find_package(KF6 ${KF6_MIN_VERSION} REQUIRED COMPONENTS I18n Service)    # ki18n_install(); application names from .desktop files
find_package(Qt6GuiPrivate ${QT_MIN_VERSION} REQUIRED NO_MODULE)       # QNativeInterface::Private::QWaylandWindow
find_package(Plasma REQUIRED)                                          # plasma_add_applet(), Plasma::Applet
find_package(PlasmaWaylandProtocols 1.23 REQUIRED)                     # plasma-window-management.xml, org-kde-plasma-virtual-desktop.xml (version 4)

set(APPLET_ID io.github.krokuspokus.windowiconbar)

# Plasma loads the translations of an applet from the catalog plasma_applet_<id>
add_definitions(-DTRANSLATION_DOMAIN=\"plasma_applet_${APPLET_ID}\")

plasma_add_applet(${APPLET_ID}
    QML_SOURCES
        qml/main.qml
        qml/WindowButton.qml
        qml/WindowToolTip.qml
        qml/config.qml
        qml/ConfigGeneral.qml
    CPP_SOURCES
        src/windowmodel.cpp
        src/windowmodel.h
    RESOURCES
        main.xml
    GENERATE_APPLET_CLASS
)

qt6_generate_wayland_protocol_client_sources(${APPLET_ID}
    PRIVATE_CODE
    FILES
        ${PLASMA_WAYLAND_PROTOCOLS_DIR}/plasma-window-management.xml
        ${PLASMA_WAYLAND_PROTOCOLS_DIR}/org-kde-plasma-virtual-desktop.xml
)

# The generated QML type registration includes the header by its bare name
target_include_directories(${APPLET_ID} PRIVATE ${CMAKE_CURRENT_SOURCE_DIR}/src)

target_link_libraries(${APPLET_ID} PRIVATE
    Qt::Core
    Qt::Gui
    Qt::GuiPrivate
    Qt::Qml
    Qt::Quick
    Qt::Concurrent
    KF6::Service
    Qt::WaylandClient
)

# po/<language>/plasma_applet_<id>.po -> installed as .mo
ki18n_install(po)
