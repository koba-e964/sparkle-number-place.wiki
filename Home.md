Now available on [https://sparkle-sudoku-solver.herokuapp.com/](https://sparkle-sudoku-solver.herokuapp.com/).



Note on deployment
```
$ heroku container:push 
Sending build context to Docker daemon 186.4 kB
Step 1/13 : FROM httpd:2.4
 ---> f316d5949bb0
Step 2/13 : ENV MINISAT_VERSION 2.2.0
 ---> Using cache
 ---> 8b96b7e5836c
Step 3/13 : RUN apt-get update &&     apt-get install -y     	    curl 	    g++ 	    gem 	    make 	    ruby 	    yum 	    zlib1g-dev
 ---> Using cache
 ---> 01c356dcace4
Step 4/13 : RUN curl -L http://minisat.se/downloads/minisat-${MINISAT_VERSION}.tar.gz     >/tmp/minisat-${MINISAT_VERSION}.tar.gz &&     cd /tmp &&     tar zxf minisat-${MINISAT_VERSION}.tar.gz
 ---> Using cache
 ---> 420f926984f1
Step 5/13 : RUN cd /tmp/minisat &&     export MROOT=`pwd` &&     cd core && make rs && cd .. &&     cd simp && make rs && cd .. &&     cp -p core/minisat_static /usr/local/bin/minisat22_core &&     cp -p simp/minisat_static /usr/local/bin/minisat22_simp
 ---> Using cache
 ---> 66a7d907bc81
Step 6/13 : RUN cd /usr/local/bin &&     ln -s minisat22_core minisat
 ---> Using cache
 ---> 3e81832a1ba6
Step 7/13 : RUN sed -ri 's/#LoadModule cgid_module/LoadModule cgid_module/g;              s/Options Indexes FollowSymLinks/Options Indexes FollowSymLinks ExecCGI/g;              s/#AddHandler cgi-script .cgi/AddHandler cgi-script .rb .pl .cgi/g' /usr/local/apache2/conf/httpd.conf
 ---> Using cache
 ---> 93ac06565e51
Step 8/13 : EXPOSE 80 80
 ---> Using cache
 ---> 31dea6708dd8
Step 9/13 : COPY files/gen-cnf.rb /usr/local/apache2/htdocs/gen-cnf.rb
 ---> 89a66d1a6689
Removing intermediate container dc206958f995
Step 10/13 : RUN chmod a+x /usr/local/apache2/htdocs/gen-cnf.rb
 ---> Running in 7dd0626c9d96
 ---> 1064c2ac079f
Removing intermediate container 7dd0626c9d96
Step 11/13 : COPY files/handler.rb /usr/local/apache2/htdocs/handler.rb
 ---> 46c1ed0f2dda
Removing intermediate container fb6381e4e384
Step 12/13 : RUN chmod a+x /usr/local/apache2/htdocs/handler.rb
 ---> Running in ca1a7fa67491
 ---> 7af09916047e
Removing intermediate container ca1a7fa67491
Step 13/13 : COPY files/index.html /usr/local/apache2/htdocs/index.html
 ---> 1e7a71852b93
Removing intermediate container f93929edeec6
Successfully built 1e7a71852b93
The push refers to a repository [registry.heroku.com/sparkle-sudoku-solver/web]
68422698f5cc: Pushed 
af543c01d744: Pushed 
5cfa10e2d863: Pushed 
81cafbc89c7a: Pushed 
d7ffb6f22450: Pushed 
38625d3b26b6: Pushed 
3aba0ea84b6e: Pushed 
5f0c09555780: Pushed 
e39e2811255e: Pushed 
9ce897855b2e: Pushed 
e62aea9889eb: Pushed 
efe6d8194a9f: Pushed 
d4d164dfebb6: Pushed 
cd0e01770f2a: Pushed 
9feccb840a3a: Pushed 
c86b3fdc78cf: Pushed 
d17d48b2382a: Pushed 
latest: digest: sha256:8a060a2ceba13a4db2fe25106025dcdbcc8c3b9133fe65515979f223d5c48de2 size: 3867
```