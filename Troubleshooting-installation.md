## When trying to start nodecg, it says 'nodecg' is not recognized as an internal or external command, operable program or batch file

Make sure you installed nodecg-cli. If you haven't, enter `npm install -g nodecg-cli` in command prompt. Restart command prompt and start nodecg again. 

If that doesn't work, enter: 

    npm config get prefix
    set PATH=%PATH%;[result from npm config get prefix] 

into command prompt. Then restart command prompt and try starting nodecg again.

## nodecg-cli requires that git be available in your PATH.

Install [git](https://git-scm.com/). Make sure to select 'Use Git from the Windows Command Prompt' if you're on Windows. After installing, restart command prompt.

## The dashboard is all [messed up](http://i.imgur.com/jFppm3W.png).

In the command prompt in the nodecg directory, type in:

    npm install -g bower
    bower install
Then restart nodecg.

## Some other problem

Try joining the [NodeCG Gitter chat](https://gitter.im/nodecg/nodecg). Someone there might be able to help you install NodeCG and get it running.