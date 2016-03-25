# Introduction

Phoxy stands for scalability, flexibility and transparency in terms of framework and language. By default you have few reserved keywords, that client treats as commands, and every unknown is ignored. It means that you free to transfer your data in any way you want.
But obviously that not flexible enough. So you easily could `Override` method, discarding any default behaviour, and code it for your needs from scratch. Any default handlers is stored in `phoxy._.api.keyword`, and invoked from `phoxy.ApiAnswer`.

# Scalability

Phoxy way offers automatically behaviour extension on each unexpected routine. If you switch phoxy to scalability mode, any unknown keyword, recieved from server, treated as command. Unknown command, if no handler currently available. For explaining, imagine exception handler: it silly to load any possible exception handler, just in case it would happen. Rather than, phoxy prefer load code on demand.

# Autoloading code

Consider unknown keyword situation as exception. We do not all possible words that would happen in our talk, but when they happens, we immediately download code how to work with them. Ofcourse it possible only when you online. If you send any data on local loop, please be sure, you could provide source code that covers it.

# Reserved words from-the-box

* insert - id of html tag, where we should insert rendered data
* replace - id of html tag, which should be replaced with rendered data
* script - script that should be loaded before task marked 'done'
* before - script that should be loaded before task begin rendering
* routeline - script function that should be