Here are some of the snippets for various S3 clients in different languages.

## Ruby
**AWS-S3**

    AWS::S3::Base.establish_connection!(
           :access_key_id => "123",
           :secret_access_key => "abc",
           :server => "localhost",
           :port => "10001" )

**Right AWS**

     RightAws::S3Interface.new('1E3GDYEOGFJPIT7','hgTHt68JY07JKUY08ftHYtERkjgtfERn57',
                           {:multi_thread => false, :server => 'localhost',
                            :port => 10453, :protocol => 'http',:no_subdomains => true }

## Command Line Tools
**s3cmd**

For S3 cmd you need to setup your dns to contain subdomain buckets since it doesn't do path style S3 requests.
You can use a config like this to make it work.

    [default]
    access_key = asf
    bucket_location = US
    cloudfront_host = cloudfront.amazonaws.com
    cloudfront_resource = /2010-07-15/distribution
    default_mime_type = binary/octet-stream
    delete_removed = False
    dry_run = False
    encoding = UTF-8
    encrypt = False
    follow_symlinks = False
    force = False
    get_continue = False
    gpg_command = None
    gpg_decrypt = %(gpg_command)s -d --verbose --no-use-agent --batch --yes --passphrase-fd %(passphrase_fd)s -o %(output_file)s %(input_fil
e)s
    gpg_encrypt = %(gpg_command)s -c --verbose --no-use-agent --batch --yes --passphrase-fd %(passphrase_fd)s -o %(output_file)s %(input_fil
e)s
    gpg_passphrase = asdfasdf
    guess_mime_type = True
    host_base = localhost:10001
    host_bucket = %(bucket)s.localhost:10001
    human_readable_sizes = False
    list_md5 = False
    log_target_prefix = 
    preserve_attrs = True
    progress_meter = True
    proxy_host = 
    proxy_port = 0
    recursive = False
    recv_chunk = 4096
    reduced_redundancy = False
    secret_key = dfsj
    send_chunk = 4096
    simpledb_host = sdb.amazonaws.com
    skip_existing = False
    urlencoding_mode = normal
    use_https = False
    verbosity = WARNING
