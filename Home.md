Welcome to the wkhtmltopdf-binary-edge wiki!

##ISSUE - does not detect OS correct on jruby 

RuntimeError: Invalid platform. Must be running linux or intel-based Mac OS.
  (root) at ~/.rbenv/versions/jruby-1.7.16.1/lib/ruby/gems/shared/gems/wkhtmltopdf-binary-edge-0.12.2.1/bin/wkhtmltopdf:11
    load at org/jruby/RubyKernel.java:1081
  (root) at ~/.rbenv/versions/jruby-1.7.16.1/bin/wkhtmltopdf:23



irb(main):001:0> RUBY_PLATFORM
=> "java"


vs


host_os = RbConfig::CONFIG['host_os']
=> "darwin"


See http://stackoverflow.com/questions/11784109/detecting-operating-systems-in-ruby