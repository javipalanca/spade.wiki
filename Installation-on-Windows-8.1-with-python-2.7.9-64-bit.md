Before proceeding with installation be informed that,
 1. spade 2.2 with python 3 does not work, you need to have python 2 installed on your computer
 2. This instruction document is for Windows
 3. You need Visual Studio or mingw, this instruction document is for Visual Studio. If you don't have Visual Studio you can download from here: https://www.visualstudio.com/en-us/downloads/download-visual-studio-vs.aspx and install
 4. You need to git clone the code from https://github.com/javipalanca/spade

If you try regular pip installation of spade instead of using the code from github, you'll encouter following error,

    pip.exe install SPADE
    Downloading/unpacking SPADE
      Running setup.py (path:c:\users\saint\appdata\local\temp\pip_build_Saint\SPADE\setup.py) egg_info for package SPADE

        package init file 'xmppd\socker\__init__.py' not found (or not a regular file)
    Downloading/unpacking pexpect (from SPADE)
      Running setup.py (path:c:\users\saint\appdata\local\temp\pip_build_Saint\pexpect\setup.py) egg_info for package pexpect
        Traceback (most recent call last):
          File "<string>", line 17, in <module>
          File "c:\users\saint\appdata\local\temp\pip_build_Saint\pexpect\setup.py", line 3, in <module>
            from pexpect import __version__
          File "pexpect\__init__.py", line 89, in <module>
            support it. Pexpect is intended for UNIX-like operating systems.''')
        ImportError: No module named resource

        A critical module was not found. Probably this operating system does not support it. Pexpect is intended for UNIX-like operating systems.
        Complete output from command python setup.py egg_info:
        Traceback (most recent call last):

      File "<string>", line 17, in <module>

      File "c:\users\saint\appdata\local\temp\pip_build_Saint\pexpect\setup.py", line 3, in <module> 
        from pexpect import __version__

      File "pexpect\__init__.py", line 89, in <module> support it. Pexpect is intended for UNIX-like operating systems.''')

    ImportError: No module named resource

    A critical module was not found. Probably this operating system does not support it. Pexpect is intended for UNIX-like operating systems.

    ----------------------------------------
    Cleaning up...
    Command python setup.py egg_info failed with error code 1 in c:\users\saint\appdata\local\temp\pip_build_Saint\pexpect
    Storing debug log for failure in C:\Users\Saint\pip\pip.log

Here's the procedure that led to successful installation. In my system, python 2.7.9 is already installed on system's path variable. I have Visual Studio 2013 installed on my computer.

I fired up a "vs2012 x86 Native Tools Command Prompt" from start menu. Then applied these commands,

    SET VS100COMNTOOLS=%VS120COMNTOOLS%
    SET VS90COMNTOOLS=%VS120COMNTOOLS%

%VS120COMNTOOLS is for Visual Studio 2013, %VS110COMNTOOLS is for Visual Studio 2012 and so on. If you have a different version of Visual Studio installed this might be useful.

Then I cloned latest spade from github (this step is important, because old version from google code did not work for me)

    git clone https://github.com/javipalanca/spade.wiki.git

cd to the source spade directory where you cloned. Then run,

    python setup.py install

this will give an error ending with

    Processing dependencies for SPADE==2.2
    Searching for pywin32
    Reading https://pypi.python.org/simple/pywin32/
    Reading http://sf.net/projects/pywin32
    Reading http://sourceforge.net/project/showfiles.php?group_id=78018
    Reading https://sourceforge.net/projects/pywin32/files/pywin32/
    No local packages or download links found for pywin32
    error: Could not find suitable distribution for Requirement.parse('pywin32')

But don't be alarmed. Simply install pywin32-219.win-amd64-py2.7.exe from http://sourceforge.net/projects/pywin32/files/pywin32/ If you get an error at the end of installation, look into this, http://stackoverflow.com/questions/11106281/error-installing-and-running-pywin32-2-7/21081675#comment47074519_21081675

And then, run the command again. This will succeed with following output,

    python setup.py install
    running install
    running bdist_egg
    running egg_info
    writing requirements to SPADE.egg-info\requires.txt
    writing SPADE.egg-info\PKG-INFO
    writing top-level names to SPADE.egg-info\top_level.txt
    writing dependency_links to SPADE.egg-info\dependency_links.txt
    package init file 'xmppd\socker\__init__.py' not found (or not a regular file)
    reading manifest file 'SPADE.egg-info\SOURCES.txt'
    reading manifest template 'MANIFEST.in'
    writing manifest file 'SPADE.egg-info\SOURCES.txt'
    installing library code to build\bdist.win-amd64\egg
    running install_lib
    running build_py
    running build_ext
    creating build\bdist.win-amd64\egg
    creating build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\ACLMessage.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\ACLParser.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\Agent.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\AID.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\AMS.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\BasicFipaDateTime.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\bdi.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\Behaviour.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\colors.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\content.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\dblite.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\DF.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\ECLiPSeKB.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\Envelope.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\fipa.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\FIPAMessage.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\FlexQueue.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\Flora2KB.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\kb.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\logic.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\MessageReceiver.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\msgtypes.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\MTP.py -> build\bdist.win-amd64\egg\spade
    creating build\bdist.win-amd64\egg\spade\mtps
    copying build\lib.win-amd64-2.7\spade\mtps\http.py -> build\bdist.win-amd64\egg\spade\mtps
    copying build\lib.win-amd64-2.7\spade\mtps\simba.py -> build\bdist.win-amd64\egg\spade\mtps
    copying build\lib.win-amd64-2.7\spade\mtps\__init__.py -> build\bdist.win-amd64\egg\spade\mtps
    copying build\lib.win-amd64-2.7\spade\odict.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\Organization.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\Organization_new.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\peer2peer.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\Platform.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\pubsub.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\pygooglechart.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\pyparsing.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\pyratemp.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\pyxf.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\RDF0Parser.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\ReceivedObject.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\RPC.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\SIMBA.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\SL0Parser.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\socialnetwork.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\SpadeConfigParser.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\spade_backend.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\SPARQLKB.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\SWIKB.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\tbcbp.py -> build\bdist.win-amd64\egg\spade
    creating build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\404.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\501.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\503.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\admin.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\agents.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\agent_roster.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\colorbox.css -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\default.css -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\favicon.ico -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\header.pyra -> build\bdist.win-amd64\egg\spade\templates
    creating build\bdist.win-amd64\egg\spade\templates\images
    copying build\lib.win-amd64-2.7\spade\templates\images\border.png -> build\bdist.win-amd64\egg\spade\templates\images
    copying build\lib.win-amd64-2.7\spade\templates\images\controls.png -> build\bdist.win-amd64\egg\spade\templates\images
    creating build\bdist.win-amd64\egg\spade\templates\images\internet_explorer
    copying build\lib.win-amd64-2.7\spade\templates\images\internet_explorer\borderBottomCenter.png -> build\bdist.win-amd64\egg\spade\templates\images\internet_exp
    lorer
    copying build\lib.win-amd64-2.7\spade\templates\images\internet_explorer\borderBottomLeft.png -> build\bdist.win-amd64\egg\spade\templates\images\internet_explo
    rer
    copying build\lib.win-amd64-2.7\spade\templates\images\internet_explorer\borderBottomRight.png -> build\bdist.win-amd64\egg\spade\templates\images\internet_expl
    orer
    copying build\lib.win-amd64-2.7\spade\templates\images\internet_explorer\borderMiddleLeft.png -> build\bdist.win-amd64\egg\spade\templates\images\internet_explo
    rer
    copying build\lib.win-amd64-2.7\spade\templates\images\internet_explorer\borderMiddleRight.png -> build\bdist.win-amd64\egg\spade\templates\images\internet_expl
    orer
    copying build\lib.win-amd64-2.7\spade\templates\images\internet_explorer\borderTopCenter.png -> build\bdist.win-amd64\egg\spade\templates\images\internet_explor
    er
    copying build\lib.win-amd64-2.7\spade\templates\images\internet_explorer\borderTopLeft.png -> build\bdist.win-amd64\egg\spade\templates\images\internet_explorer

    copying build\lib.win-amd64-2.7\spade\templates\images\internet_explorer\borderTopRight.png -> build\bdist.win-amd64\egg\spade\templates\images\internet_explore
    r
    copying build\lib.win-amd64-2.7\spade\templates\images\loading.gif -> build\bdist.win-amd64\egg\spade\templates\images
    copying build\lib.win-amd64-2.7\spade\templates\images\loading_background.png -> build\bdist.win-amd64\egg\spade\templates\images
    copying build\lib.win-amd64-2.7\spade\templates\images\overlay.png -> build\bdist.win-amd64\egg\spade\templates\images
    copying build\lib.win-amd64-2.7\spade\templates\images\spade_logo_noalpha.png -> build\bdist.win-amd64\egg\spade\templates\images
    copying build\lib.win-amd64-2.7\spade\templates\images\templatemo_background_section_top_bg.png -> build\bdist.win-amd64\egg\spade\templates\images
    copying build\lib.win-amd64-2.7\spade\templates\images\templatemo_middle_section_box_bg.png -> build\bdist.win-amd64\egg\spade\templates\images
    copying build\lib.win-amd64-2.7\spade\templates\jquery.colorbox-min.js -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\jquery.colorbox.js -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\log.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\login.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\magwood.css -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\message.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\messages.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\quirksmode.css -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\raphael-min.js -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\rosterdb.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\search.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\sentmsg.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\sequence-diagram-min.js -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\services.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\statusGreen.png -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\statusRed.png -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\statusYellow.png -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\table.css -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\table_blue.css -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\underscore-min.js -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\webadmin_indigo.pyra -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\templates\__init__.py -> build\bdist.win-amd64\egg\spade\templates
    copying build\lib.win-amd64-2.7\spade\Unit.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\Unit_new.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\wui.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\XMLCodec.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\XSBKB.py -> build\bdist.win-amd64\egg\spade
    copying build\lib.win-amd64-2.7\spade\__init__.py -> build\bdist.win-amd64\egg\spade
    creating build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\api.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\BaseDB.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\Checker.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\constants.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\errors.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\FileObject.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\HandshakeSettings.py -> build\bdist.win-amd64\egg\tlslite
    creating build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\integration\AsyncStateMachine.py -> build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\integration\ClientHelper.py -> build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\integration\HTTPTLSConnection.py -> build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\integration\IMAP4_TLS.py -> build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\integration\IntegrationHelper.py -> build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\integration\POP3_TLS.py -> build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\integration\SMTP_TLS.py -> build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\integration\TLSAsyncDispatcherMixIn.py -> build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\integration\TLSSocketServerMixIn.py -> build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\integration\TLSTwistedProtocolWrapper.py -> build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\integration\XMLRPCTransport.py -> build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\integration\__init__.py -> build\bdist.win-amd64\egg\tlslite\integration
    copying build\lib.win-amd64-2.7\tlslite\mathtls.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\messages.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\Session.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\SessionCache.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\SharedKeyDB.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\TLSConnection.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\TLSRecordLayer.py -> build\bdist.win-amd64\egg\tlslite
    creating build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\AES.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\ASN1Parser.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\cipherfactory.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\codec.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\compat.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\Cryptlib_AES.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\Cryptlib_RC4.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\Cryptlib_TripleDES.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\cryptomath.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\dateFuncs.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\hmac.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\jython_compat.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\keyfactory.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\OpenSSL_AES.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\OpenSSL_RC4.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\OpenSSL_RSAKey.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\OpenSSL_TripleDES.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\PyCrypto_AES.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\PyCrypto_RC4.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\PyCrypto_RSAKey.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\PyCrypto_TripleDES.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\Python_AES.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\Python_RC4.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\Python_RSAKey.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\RC4.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\rijndael.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\RSAKey.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\TripleDES.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\win32prng.c -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\win32prng.pyd -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\xmltools.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\utils\__init__.py -> build\bdist.win-amd64\egg\tlslite\utils
    copying build\lib.win-amd64-2.7\tlslite\VerifierDB.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\X509.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\X509CertChain.py -> build\bdist.win-amd64\egg\tlslite
    copying build\lib.win-amd64-2.7\tlslite\__init__.py -> build\bdist.win-amd64\egg\tlslite
    creating build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\auth.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\browser.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\client.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\commands.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\debug.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\dispatcher.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\features.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\filetransfer.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\protocol.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\roster.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\session.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\simplexml.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\transports.py -> build\bdist.win-amd64\egg\xmpp
    copying build\lib.win-amd64-2.7\xmpp\__init__.py -> build\bdist.win-amd64\egg\xmpp
    creating build\bdist.win-amd64\egg\xmppd
    copying build\lib.win-amd64-2.7\xmppd\generate-cert.py -> build\bdist.win-amd64\egg\xmppd
    copying build\lib.win-amd64-2.7\xmppd\locales.py -> build\bdist.win-amd64\egg\xmppd
    creating build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\config.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\db_fake.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\dialback.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\jep0077.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\jep0078.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\message.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\muc.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\oob.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\pubsub.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\roster.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\router.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\stream.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\webadmin.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\wq.py -> build\bdist.win-amd64\egg\xmppd\modules
    copying build\lib.win-amd64-2.7\xmppd\modules\__init__.py -> build\bdist.win-amd64\egg\xmppd\modules
    creating build\bdist.win-amd64\egg\xmppd\socker
    copying build\lib.win-amd64-2.7\xmppd\socker\router.py -> build\bdist.win-amd64\egg\xmppd\socker
    copying build\lib.win-amd64-2.7\xmppd\socker\socker.py -> build\bdist.win-amd64\egg\xmppd\socker
    copying build\lib.win-amd64-2.7\xmppd\xmppd.py -> build\bdist.win-amd64\egg\xmppd
    copying build\lib.win-amd64-2.7\xmppd\__init__.py -> build\bdist.win-amd64\egg\xmppd
    byte-compiling build\bdist.win-amd64\egg\spade\ACLMessage.py to ACLMessage.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\ACLParser.py to ACLParser.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\Agent.py to Agent.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\AID.py to AID.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\AMS.py to AMS.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\BasicFipaDateTime.py to BasicFipaDateTime.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\bdi.py to bdi.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\Behaviour.py to Behaviour.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\colors.py to colors.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\content.py to content.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\dblite.py to dblite.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\DF.py to DF.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\ECLiPSeKB.py to ECLiPSeKB.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\Envelope.py to Envelope.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\fipa.py to fipa.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\FIPAMessage.py to FIPAMessage.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\FlexQueue.py to FlexQueue.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\Flora2KB.py to Flora2KB.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\kb.py to kb.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\logic.py to logic.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\MessageReceiver.py to MessageReceiver.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\msgtypes.py to msgtypes.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\MTP.py to MTP.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\mtps\http.py to http.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\mtps\simba.py to simba.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\mtps\__init__.py to __init__.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\odict.py to odict.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\Organization.py to Organization.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\Organization_new.py to Organization_new.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\peer2peer.py to peer2peer.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\Platform.py to Platform.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\pubsub.py to pubsub.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\pygooglechart.py to pygooglechart.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\pyparsing.py to pyparsing.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\pyratemp.py to pyratemp.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\pyxf.py to pyxf.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\RDF0Parser.py to RDF0Parser.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\ReceivedObject.py to ReceivedObject.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\RPC.py to RPC.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\SIMBA.py to SIMBA.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\SL0Parser.py to SL0Parser.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\socialnetwork.py to socialnetwork.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\SpadeConfigParser.py to SpadeConfigParser.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\spade_backend.py to spade_backend.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\SPARQLKB.py to SPARQLKB.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\SWIKB.py to SWIKB.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\tbcbp.py to tbcbp.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\templates\__init__.py to __init__.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\Unit.py to Unit.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\Unit_new.py to Unit_new.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\wui.py to wui.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\XMLCodec.py to XMLCodec.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\XSBKB.py to XSBKB.pyc
    byte-compiling build\bdist.win-amd64\egg\spade\__init__.py to __init__.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\api.py to api.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\BaseDB.py to BaseDB.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\Checker.py to Checker.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\constants.py to constants.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\errors.py to errors.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\FileObject.py to FileObject.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\HandshakeSettings.py to HandshakeSettings.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\integration\AsyncStateMachine.py to AsyncStateMachine.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\integration\ClientHelper.py to ClientHelper.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\integration\HTTPTLSConnection.py to HTTPTLSConnection.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\integration\IMAP4_TLS.py to IMAP4_TLS.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\integration\IntegrationHelper.py to IntegrationHelper.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\integration\POP3_TLS.py to POP3_TLS.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\integration\SMTP_TLS.py to SMTP_TLS.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\integration\TLSAsyncDispatcherMixIn.py to TLSAsyncDispatcherMixIn.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\integration\TLSSocketServerMixIn.py to TLSSocketServerMixIn.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\integration\TLSTwistedProtocolWrapper.py to TLSTwistedProtocolWrapper.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\integration\XMLRPCTransport.py to XMLRPCTransport.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\integration\__init__.py to __init__.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\mathtls.py to mathtls.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\messages.py to messages.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\Session.py to Session.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\SessionCache.py to SessionCache.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\SharedKeyDB.py to SharedKeyDB.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\TLSConnection.py to TLSConnection.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\TLSRecordLayer.py to TLSRecordLayer.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\AES.py to AES.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\ASN1Parser.py to ASN1Parser.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\cipherfactory.py to cipherfactory.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\codec.py to codec.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\compat.py to compat.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\Cryptlib_AES.py to Cryptlib_AES.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\Cryptlib_RC4.py to Cryptlib_RC4.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\Cryptlib_TripleDES.py to Cryptlib_TripleDES.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\cryptomath.py to cryptomath.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\dateFuncs.py to dateFuncs.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\hmac.py to hmac.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\jython_compat.py to jython_compat.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\keyfactory.py to keyfactory.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\OpenSSL_AES.py to OpenSSL_AES.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\OpenSSL_RC4.py to OpenSSL_RC4.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\OpenSSL_RSAKey.py to OpenSSL_RSAKey.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\OpenSSL_TripleDES.py to OpenSSL_TripleDES.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\PyCrypto_AES.py to PyCrypto_AES.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\PyCrypto_RC4.py to PyCrypto_RC4.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\PyCrypto_RSAKey.py to PyCrypto_RSAKey.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\PyCrypto_TripleDES.py to PyCrypto_TripleDES.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\Python_AES.py to Python_AES.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\Python_RC4.py to Python_RC4.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\Python_RSAKey.py to Python_RSAKey.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\RC4.py to RC4.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\rijndael.py to rijndael.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\RSAKey.py to RSAKey.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\TripleDES.py to TripleDES.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\xmltools.py to xmltools.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\__init__.py to __init__.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\VerifierDB.py to VerifierDB.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\X509.py to X509.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\X509CertChain.py to X509CertChain.pyc
    byte-compiling build\bdist.win-amd64\egg\tlslite\__init__.py to __init__.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\auth.py to auth.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\browser.py to browser.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\client.py to client.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\commands.py to commands.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\debug.py to debug.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\dispatcher.py to dispatcher.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\features.py to features.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\filetransfer.py to filetransfer.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\protocol.py to protocol.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\roster.py to roster.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\session.py to session.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\simplexml.py to simplexml.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\transports.py to transports.pyc
    byte-compiling build\bdist.win-amd64\egg\xmpp\__init__.py to __init__.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\generate-cert.py to generate-cert.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\locales.py to locales.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\config.py to config.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\db_fake.py to db_fake.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\dialback.py to dialback.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\jep0077.py to jep0077.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\jep0078.py to jep0078.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\message.py to message.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\muc.py to muc.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\oob.py to oob.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\pubsub.py to pubsub.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\roster.py to roster.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\router.py to router.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\stream.py to stream.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\webadmin.py to webadmin.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\wq.py to wq.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\modules\__init__.py to __init__.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\socker\router.py to router.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\socker\socker.py to socker.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\xmppd.py to xmppd.pyc
    byte-compiling build\bdist.win-amd64\egg\xmppd\__init__.py to __init__.pyc
    creating stub loader for tlslite\utils\win32prng.pyd
    byte-compiling build\bdist.win-amd64\egg\tlslite\utils\win32prng.py to win32prng.pyc
    creating build\bdist.win-amd64\egg\EGG-INFO
    installing scripts to build\bdist.win-amd64\egg\EGG-INFO\scripts
    running install_scripts
    running build_scripts
    creating build\bdist.win-amd64\egg\EGG-INFO\scripts
    copying build\scripts-2.7\configure.py -> build\bdist.win-amd64\egg\EGG-INFO\scripts
    copying build\scripts-2.7\runspade.py -> build\bdist.win-amd64\egg\EGG-INFO\scripts
    copying SPADE.egg-info\PKG-INFO -> build\bdist.win-amd64\egg\EGG-INFO
    copying SPADE.egg-info\SOURCES.txt -> build\bdist.win-amd64\egg\EGG-INFO
    copying SPADE.egg-info\dependency_links.txt -> build\bdist.win-amd64\egg\EGG-INFO
    copying SPADE.egg-info\requires.txt -> build\bdist.win-amd64\egg\EGG-INFO
    copying SPADE.egg-info\top_level.txt -> build\bdist.win-amd64\egg\EGG-INFO
    writing build\bdist.win-amd64\egg\EGG-INFO\native_libs.txt
    zip_safe flag not set; analyzing archive contents...
    spade.wui: module references __file__
    creating 'dist\SPADE-2.2-py2.7-win-amd64.egg' and adding 'build\bdist.win-amd64\egg' to it
    removing 'build\bdist.win-amd64\egg' (and everything under it)
    Processing SPADE-2.2-py2.7-win-amd64.egg
    removing 'd:\programfiles\python27\lib\site-packages\SPADE-2.2-py2.7-win-amd64.egg' (and everything under it)
    creating d:\programfiles\python27\lib\site-packages\SPADE-2.2-py2.7-win-amd64.egg
    Extracting SPADE-2.2-py2.7-win-amd64.egg to d:\programfiles\python27\lib\site-packages
    SPADE 2.2 is already the active version in easy-install.pth
    Installing configure.py script to D:\ProgramFiles\Python27\Scripts
    Installing runspade.py script to D:\ProgramFiles\Python27\Scripts

    Installed d:\programfiles\python27\lib\site-packages\spade-2.2-py2.7-win-amd64.egg
    Processing dependencies for SPADE==2.2
    Searching for unittest-xml-reporting
    Reading https://pypi.python.org/simple/unittest-xml-reporting/
    Best match: unittest-xml-reporting 1.11.0
    Downloading https://pypi.python.org/packages/source/u/unittest-xml-reporting/unittest-xml-reporting-1.11.0.tar.gz#md5=c4ce4a45c73109ad74e064dc3410c31e
    Processing unittest-xml-reporting-1.11.0.tar.gz
    Writing c:\users\saint\appdata\local\temp\easy_install-zxd8fc\unittest-xml-reporting-1.11.0\setup.cfg
    Running unittest-xml-reporting-1.11.0\setup.py -q bdist_egg --dist-dir c:\users\saint\appdata\local\temp\easy_install-zxd8fc\unittest-xml-reporting-1.11.0\egg-d
    ist-tmp-uxmulu
    Adding unittest-xml-reporting 1.11.0 to easy-install.pth file

    Installed d:\programfiles\python27\lib\site-packages\unittest_xml_reporting-1.11.0-py2.7.egg
    Searching for SPARQLWrapper
    Reading https://pypi.python.org/simple/SPARQLWrapper/
    Best match: SPARQLWrapper 1.6.4
    Downloading https://pypi.python.org/packages/2.7/S/SPARQLWrapper/SPARQLWrapper-1.6.4-py2.7.egg#md5=1ff0d9c168ed302f03901d753a1a76c5
    Processing SPARQLWrapper-1.6.4-py2.7.egg
    Moving SPARQLWrapper-1.6.4-py2.7.egg to d:\programfiles\python27\lib\site-packages
    Adding SPARQLWrapper 1.6.4 to easy-install.pth file

    Installed d:\programfiles\python27\lib\site-packages\sparqlwrapper-1.6.4-py2.7.egg
    Searching for six>=1.4.0
    Reading https://pypi.python.org/simple/six/
    Best match: six 1.9.0
    Downloading https://pypi.python.org/packages/source/s/six/six-1.9.0.tar.gz#md5=476881ef4012262dfc8adc645ee786c4
    Processing six-1.9.0.tar.gz
    Writing c:\users\saint\appdata\local\temp\easy_install-pm_bap\six-1.9.0\setup.cfg
    Running six-1.9.0\setup.py -q bdist_egg --dist-dir c:\users\saint\appdata\local\temp\easy_install-pm_bap\six-1.9.0\egg-dist-tmp-e8pdbh
    no previously-included directories found matching 'documentation\_build'
    zip_safe flag not set; analyzing archive contents...
    six: module references __path__
    Adding six 1.9.0 to easy-install.pth file

    Installed d:\programfiles\python27\lib\site-packages\six-1.9.0-py2.7.egg
    Searching for rdflib>=2.4.2
    Reading https://pypi.python.org/simple/rdflib/
    Reading http://code.google.com/p/rdflib/
    Reading http://rdflib.net/
    Reading https://github.com/RDFLib/rdflib
    Best match: rdflib 4.2.0
    Downloading https://pypi.python.org/packages/source/r/rdflib/rdflib-4.2.0.tar.gz#md5=ac6f02229bfb1882d743de496268f8d8
    Processing rdflib-4.2.0.tar.gz
    Writing c:\users\saint\appdata\local\temp\easy_install-zkqorf\rdflib-4.2.0\setup.cfg
    Running rdflib-4.2.0\setup.py -q bdist_egg --dist-dir c:\users\saint\appdata\local\temp\easy_install-zkqorf\rdflib-4.2.0\egg-dist-tmp-yxfhgy
    no previously-included directories found matching 'docs\_build'
    warning: no previously-included files matching '*.pyc' found anywhere in distribution
    warning: no previously-included files matching '*$py.class' found anywhere in distribution
    zip_safe flag not set; analyzing archive contents...
    rdflib.__init__: module references __file__
    Adding rdflib 4.2.0 to easy-install.pth file
    Installing rdf2dot-script.py script to D:\ProgramFiles\Python27\Scripts
    Installing rdf2dot.exe script to D:\ProgramFiles\Python27\Scripts
    Installing csv2rdf-script.py script to D:\ProgramFiles\Python27\Scripts
    Installing csv2rdf.exe script to D:\ProgramFiles\Python27\Scripts
    Installing rdfpipe-script.py script to D:\ProgramFiles\Python27\Scripts
    Installing rdfpipe.exe script to D:\ProgramFiles\Python27\Scripts
    Installing rdfs2dot-script.py script to D:\ProgramFiles\Python27\Scripts
    Installing rdfs2dot.exe script to D:\ProgramFiles\Python27\Scripts
    Installing rdfgraphisomorphism-script.py script to D:\ProgramFiles\Python27\Scripts
    Installing rdfgraphisomorphism.exe script to D:\ProgramFiles\Python27\Scripts

    Installed d:\programfiles\python27\lib\site-packages\rdflib-4.2.0-py2.7.egg
    Searching for html5lib
    Reading https://pypi.python.org/simple/html5lib/
    Best match: html5lib 1.0b3
    Downloading https://pypi.python.org/packages/source/h/html5lib/html5lib-1.0b3.tar.gz#md5=10c166c7931c9630ce50a5bb9b62ef32
    Processing html5lib-1.0b3.tar.gz
    Writing c:\users\saint\appdata\local\temp\easy_install-l8jujk\html5lib-1.0b3\setup.cfg
    Running html5lib-1.0b3\setup.py -q bdist_egg --dist-dir c:\users\saint\appdata\local\temp\easy_install-l8jujk\html5lib-1.0b3\egg-dist-tmp-7vqquu
    zip_safe flag not set; analyzing archive contents...
    Adding html5lib 1.0b3 to easy-install.pth file

    Installed d:\programfiles\python27\lib\site-packages\html5lib-1.0b3-py2.7.egg
    Searching for pyparsing
    Reading https://pypi.python.org/simple/pyparsing/
    Reading http://pyparsing.sourceforge.net/
    Reading http://pyparsing.wikispaces.com/
    Reading http://sourceforge.net/project/showfiles.php?group_id=97203
    Reading http://sourceforge.net/projects/pyparsing
    Best match: pyparsing 2.0.3
    Downloading https://pypi.python.org/packages/source/p/pyparsing/pyparsing-2.0.3.zip#md5=0a5ec41bb650aed802751a311b5d820d
    Processing pyparsing-2.0.3.zip
    Writing c:\users\saint\appdata\local\temp\easy_install-zccyvy\pyparsing-2.0.3\setup.cfg
    Running pyparsing-2.0.3\setup.py -q bdist_egg --dist-dir c:\users\saint\appdata\local\temp\easy_install-zccyvy\pyparsing-2.0.3\egg-dist-tmp-jsnpav
    zip_safe flag not set; analyzing archive contents...
    pyparsing: module MAY be using inspect.stack
    Adding pyparsing 2.0.3 to easy-install.pth file

    Installed d:\programfiles\python27\lib\site-packages\pyparsing-2.0.3-py2.7.egg
    Searching for isodate
    Reading https://pypi.python.org/simple/isodate/
    Best match: isodate 0.5.1
    Downloading https://pypi.python.org/packages/source/i/isodate/isodate-0.5.1.tar.gz#md5=22232a6b0f5d320610ae45722c1b9542
    Processing isodate-0.5.1.tar.gz
    Writing c:\users\saint\appdata\local\temp\easy_install-sunc37\isodate-0.5.1\setup.cfg
    Running isodate-0.5.1\setup.py -q bdist_egg --dist-dir c:\users\saint\appdata\local\temp\easy_install-sunc37\isodate-0.5.1\egg-dist-tmp-lvyzsd
    zip_safe flag not set; analyzing archive contents...
    Adding isodate 0.5.1 to easy-install.pth file

    Installed d:\programfiles\python27\lib\site-packages\isodate-0.5.1-py2.7.egg
    Searching for pywin32==219
    Best match: pywin32 219
    Adding pywin32 219 to easy-install.pth file

    Using d:\programfiles\python27\lib\site-packages
    Finished processing dependencies for SPADE==2.2

Anything that works is cool!