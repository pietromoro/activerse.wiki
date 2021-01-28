Welcome to the activerse wiki!

Activerse is a small terminal tool that enables to to fill out your secret credentials and to execute some initial code in a simple way!
With a very minimalist and simple DSL you can create the structure of a credentials file, that can then be filled in a single
`$ rails g activerse:fill` command! You can than make use of the `Rails.application.credentials` hash as you would do normally in your application.

## First steps
After you run `rails g activerse:install`, the first thing you want to do is setup your `activerse.rb` initializer: inside the
```ruby
config.credentials do
end
```
block you can setup the structure of the `credentials.yaml.enc` file.  
Following there are all the methods that activerse will provide:  


```ruby
section "Section Title", :a_key do
end
# => Rails.application.credentials[:a_key][...]
```
if you don't specify a symbol to use as a key activerse will use you title (stripped, underscorized and symbolized). `section` will not set a value, it's intended to be used as a sort-of separator. You can nest multiple `section` together.  
If you don't want to display a title while filling out the `credentials`, you can use
```ruby
subsection :a_key do
end
```
Which will do the same thing as section but it won't display a title.


To actually set some values you'll want to use
```ruby
set :a_key, to: "Your setting"
```
This works best in conjunction with
```ruby
ask "A question:"
 # => Returns what the user has inputted
```
For example:
```ruby
set :a_key, to: ask("Insert your secret:")
```


If you want to do all in one go there's a shortcut, which will also get the curret value (if set) of the key and display it on the screen, leaving you to decide if you want to keep it (by just pressing enter) or to discard it and set a new one (by actually entering the new value)
```ruby
ask_and_set :a_key, "Insert your secret:"
```



There are then two convenience methods:
```ruby
get :a_key
 # => Returns the value of the key if present
```
```ruby
save_to_database MyModel, with: { my_field: 'Hello', my_field2: 'World' }
 # => Performs a MyModel.create! with the params passed by 'with' and sets my_model: true
```



## Examples
This example guides the user to quickly set up their email credentials with a simple command line interface.
```ruby
config.credentials do
  section "Email SMTP Setup", :smtp do
    subsection :url_options do
      ask_and_set :host, "Insert your host here:"
    end
    subsection :settings do
      set :address, to: "smpt.gmail.com" if get(:address).nil?
      set :port, to: "587" if get(:port).nil?
      set :authentication, to: "plain" if get(:authentication).nil?
      set :enable_starttls_auto, to: true if get(:enable_starttls_auto).nil?

      ask_and_set :address, "SMTP Address:"
      ask_and_set :port, "SMTP Port:"
      ask_and_set :user_name, "SMTP Username:"
      ask_and_set :password, "SMTP Password:"
      ask_and_set :authentication, "SMTP Authentication Type:"
      ask_and_set :enable_starttls_auto, "SMTP Start TLS auto:"
    end
  end
end
```
Then in your `environments/production.rb` you can
```ruby
config.action_mailer.default_url_options = Rails.application.credentials.dig(:smpt, :url_options)
config.action_mailer.delivery_method = :smtp
config.action_mailer.smpt_settings = Rails.application.credentials.dig(:smpt, :settings)
```