Here are some of the snippets for various S3 clients in different languages.

## Ruby
**AWS-S3**
`AWS::S3::Base.establish_connection!(
:access_key_id => "123",
:secret_access_key => "abc",
:server => "localhost",
:port => "10001" )`

**Right AWS**
`RightAws::S3Interface.new('1E3GDYEOGFJPIT7','hgTHt68JY07JKUY08ftHYtERkjgtfERn57',
                           {:multi_thread => false, :server => 'localhost',
                            :port => 10453, :protocol => 'http',:no_subdomains => true }
`