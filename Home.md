'''
rails new RailsTkAuth --skip-active-record
'''

add the following dependencies to the GemFile

'''
gem 'mongoid'
gem 'bson_ext'
gem 'devise'
gem "omniauth-google-oauth2"
gem "omniauth-facebook"
gem 'materialize-sass', '0.97.1'
gem 'devise_token_auth'
'''

now run from the command line

'''
rails g mongoid:config
'''

