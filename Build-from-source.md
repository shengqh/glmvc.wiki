1. Install Visual Studio 2010

1. Install 7-zip to "C:\Program Files\7-Zip\"

1. download following source codes to same directory using [tortoisegit](https://code.google.com/p/tortoisegit/):
    
    git://github.com:shengqh/RCPA.Core.git

    git://github.com:shengqh/RCPA.Proteomics.git

    git://github.com:shengqh/CQS.Core.git

    git://github.com:shengqh/SQH.Lib.git

    git://github.com/shengqh/rsmc.git
    
1. open rsmc/RSMC.sln at VisualStudio 2010 and build.

1. Run DeployZip function in Deploy.cs using NUnit test. You will get RSMC.X.X.X.X.zip in your Debug/Release directory.