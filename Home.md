Install instructions

    # CMSSW area
    scram p CMSSW_5_3_23_patch1
    cd CMSSW_5_3_23_patch1/src

    # Analysis package
    mkdir SimpAnalysis
    cd SimpAnalysis
    git init
    git remote add origin git@github.com:ndaci/SimpAnalysis.git
    git fetch origin
    git pull origin master

    # Get your own branch if already existing
    git checkout --track origin/YourName
    
    # Create your own branch
    git checkout -b YourName
    git push origin YourName
    