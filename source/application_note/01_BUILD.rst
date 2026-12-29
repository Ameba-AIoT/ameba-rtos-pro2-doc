Building Environment
====================

.. contents::
   :local:
   :depth: 2

Setting up GCC Building Environment
-----------------------------------

This guide walks you through setting up the GCC building environment for AmebaPro2 and 
then building the SDK project. Follow the section according to your OS

Building the project in GCC Building Environment (Windows)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Step 1: Install the MSYS2 environment
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

MSYS2 is Linux-style terminal for Windows which enable running linux command on windows

(1) Download ``msys64_v10_3.7z`` from the `Ameba tool repo <https://github.com/Ameba-AIoT/ameba-tool-rtos-pro2/releases/download/msys64_v10_3/msys64_v10_3.7z>`_.

(2) Extract it to a simple location with **no spaces in the path**. For
    example extract it to ``C:\`` and you should have a folder named
    ``C:\msys64_v10_3\msys64`` after the extraction

Step 2: Set up the HOME folder
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

MSYS2 uses the ``HOME`` variable as your home folder inside the shell. This
folder should not contain spaces.

(1) Open **Command Prompt** (``cmd``) and check whether ``HOME`` is already
    defined on your PC:

    .. code-block:: bash

       echo %HOME%

(2) Depending on the result:

    - If the command prints ``%HOME%`` literally, then ``HOME`` is **not**
      defined. **Proceed to Step 3**
    - Else if the command prints a path, then your windows already have 
      Environment Variable named ``HOME``. Open ``msys64\etc\post-install\05-home-dir.post`` 
      with a text editor and set the ``HOME`` line to your MSYS2 home folder. For example:

      .. code-block:: bash

         HOME=<PATH_TO_YOUR_MSYS64>/home/<USER_FOLDER>

      Replace ``<PATH_TO_YOUR_MSYS64>`` with the path where you extracted MSYS2

.. note::
   By default ``<USER_FOLDER>`` is ``${USER}`` (your Windows user name). Do
   not use space characters in ``<USER_FOLDER>``, as this causes errors.

Step 3: Install CMake
^^^^^^^^^^^^^^^^^^^^^

(1) Download ``CMake`` installer from the `CMake download page <https://cmake.org/download/>`_ and
    run the installer to finish the installation.

(2) By default CMake is installed to ``C:\Program Files\CMake`` and
    ``cmake.exe`` is available in ``C:\Program Files\CMake\bin``.

Step 4: Add CMake to the MSYS2 PATH
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

(1) Double-click ``msys2_shell.cmd`` in the ``msys64`` folder to open an MSYS2 terminal.

(2) Add the CMake folder to your PATH by editing ``~/.bashrc``. You can use any text editor to 
    append the file with:
    
    .. code-block:: bash

      echo 'export PATH="/c/Program Files/CMake/bin:$PATH"' >> ~/.bashrc

    or simply run the following command on the MSYS2 terminal:

    .. code-block:: bash

      echo 'export PATH="/c/Program Files/CMake/bin:$PATH"' >> ~/.bashrc

(3) Run ``source ~/.bashrc`` or close and reopen ``msys2_shell.cmd`` so the change takes effect and then
    verify the installation:

    .. code-block:: bash

       $ cmake --version
       cmake version <VERSION_NUMBER>

       CMake suite maintained and supported by Kitware (kitware.com/cmake).

.. caution::
   In MSYS2, ``C:\`` is written as ``/c/``. If your PATH contains space
   characters, escape each space with ``\`` as shown above (or wrap the path
   in double quotes instead).

Step 5: Add toolchain to MSYS2
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

(1) Download the latest ASDK toolchain from the `Windows ASDK toolchain release page <https://github.com/Ameba-AIoT/ameba-toolchain/releases/download/V10.4.1-ameba-rtos-pro2/asdk-10.4.1-mingw32-newlib-build-3768-x86_64.zip>`_
    and extract it to the MSYS2 folder. For example, if you extract to ``C:\msys64_v10_3\msys64``,  
    you should have ``C:\msys64_v10_3\msys64\asdk-10.4.1\mingw32\newlib\bin``

(2) Next update ``~/.bashrc`` to add the latest toolchain to ``PATH``. For example, if you download 
    latest version ``asdk-10.4.1``,  update the existing logic at **Line 192** as follows:

    .. code-block:: bash
      
       if [ -d "../../asdk-10.4.1" ]; then
         echo "asdk-10.4.1 exist"
         export PATH=/asdk-10.4.1/mingw32/newlib/bin:$PATH
       elif [ -d "../../asdk-10.3.0" ]; then
       # ------------ maintain existing code -------------- 


(3) Run ``source ~/.bashrc`` or close and reopen ``msys2_shell.cmd``, then verify the toolchain:

    .. code-block:: bash

       $ arm-none-eabi-gcc --version

.. note :: 
   Recommend to use the latest provided toolchain or use the version after 10.3.0


Step 6: Build the project
^^^^^^^^^^^^^^^^^^^^^^^^^^^^

(1) Open MSYS2 terminal by double clicking ``msys2_shell.cmd``.

(2) Go to the GCC project folder inside the SDK:

    .. code-block:: bash

       cd <SDK_ROOT>/project/realtek_amebapro2_v0_example/GCC-RELEASE

    For example, if your SDK is at ``C:\ameba-rtos-pro2``, use:

    .. code-block:: bash

       cd /c/ameba-rtos-pro2/project/realtek_amebapro2_v0_example/GCC-RELEASE

.. note::
   You can get the SDK by cloning the `SDK Github repo <https://github.com/Ameba-AIoT/ameba-rtos-pro2.git>`_

(3) Create a ``build`` folder and enter it:

    .. code-block:: bash

       mkdir build && cd build

(4) Generate the makefile:

    .. code-block:: bash

       cmake .. -G"Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=../toolchain.cmake

(5) Build the project and generate the flash binary:

    .. code-block:: bash

       cmake --build . --target flash

.. note::
   If the build succeeds, you will see ``flash_ntz.bin`` in the ``build``
   folder. To build a specific example, add ``-DEXAMPLE=<EXAMPLE_FOLDER>``
   to the ``cmake`` command — see :doc:`03_MAKEFILE` for details.


Building the project in GCC Building Environment (Linux)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Step 1: Install CMake
^^^^^^^^^^^^^^^^^^^^^

Install CMake using your system package manager, for example:

.. code-block:: bash

   sudo apt-get update
   sudo apt-get install -y cmake

Verify the installation:

.. code-block:: bash

   cmake --version

Step 2: Extract the toolchain
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Download the latest ASDK toolchain from the `Linux ASDK toolchain release page <https://github.com/Ameba-AIoT/ameba-toolchain/releases/download/V10.4.1-ameba-rtos-pro2/asdk-10.4.1-linux-newlib-build-3768-x86_64.tar.bz2>`_
and extract it:

.. code-block:: bash

   tar -jxvf <PATH_TO_YOUR_TOOLCHAIN.tar.bz2> -C <DIR_TO_EXTRACT>

This creates a folder named ``asdk-10.4.1`` inside ``<DIR_TO_EXTRACT>``.

Step 3: Add the toolchain to PATH
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^

Add the toolchain to your PATH. You can run the command below in the
terminal, and also add it to ``~/.bashrc`` (or ``~/.bash_profile``) so it is
set automatically every time you open a terminal:

.. code-block:: bash

   export PATH=<DIR_TO_EXTRACT>/asdk-10.4.1/linux/newlib/bin:$PATH

Reload the configuration and verify the toolchain:

.. code-block:: bash

   source ~/.bashrc
   arm-none-eabi-gcc --version

Step 4: Build the project
^^^^^^^^^^^^^^^^^^^^^^^^^

(1) Open a Linux terminal and go to the GCC project folder inside the SDK:

    .. code-block:: bash

       cd <SDK_ROOT>/project/realtek_amebapro2_v0_example/GCC-RELEASE

(2) Create a ``build`` folder and enter it:

    .. code-block:: bash

       mkdir build && cd build

(3) Generate the makefile:

    .. code-block:: bash

       cmake .. -G"Unix Makefiles" -DCMAKE_TOOLCHAIN_FILE=../toolchain.cmake

(4) Build the project and generate the flash binary:

    .. code-block:: bash

       cmake --build . --target flash

.. note :: 
	- If building the project successfully, you can see flash_ntz.bin in the ‘build’ folder
	- If the ‘build’ folder has been used by others, you can remove ‘build’ folder first to have clean build
	- If there’s some permission issues, you can do "chmod -R 777 <PATH_TO_YOUR_SDK>"


Log UART Settings
-----------------

(1) To use AmebaPro2 log UART, the user needs to connect jumpers to
    **J21** for **FT232 (CON8)**.

(2) After using CON8 to connect to PC, you can use console tools (like
    tera term, MoBaxterm) to get log from EVB by setting baud rate as
    **115200**.

	.. image:: ../_static/01_BUILD/pro2_EVB.png
