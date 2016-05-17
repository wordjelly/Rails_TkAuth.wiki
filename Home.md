'''
rails new RailsTkAuth --skip-active-record
'''

add the following dependencies to the GemFile

'''
gem 'mongoid', '5.0.1'
gem 'bson_ext'
gem 'devise'
gem "omniauth-google-oauth2"
gem "omniauth-facebook"
gem 'materialize-sass', '0.97.1'
gem 'devise_token_auth', :git => "https://github.com/wordjelly/devise_token_auth.git"
gem 'rack-cors', :require => 'rack/cors'
'''

now run from the command line

'''
rails g mongoid:config
'''

need to make a change in the mongoid gem, to include a serialize method.

'''
def self.serialize(*args)

end
'''
