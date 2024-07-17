Getting started with [Postmark](https://postmarkapp.com/) is very easy. In order to start using the full potential of Postmark Rails Gem, you will need to:

* [Signup for a new account](https://account.postmarkapp.com/sign_up)
* Retrieve a **Server API token**, from one of the servers you created in your account
* Retrieve an **Account API token** (optional)
* Create a [sender signature](https://account.postmarkapp.com/signatures/new)

Account API token is needed only for admins, for managing account details like domains, signatures, etc.
To read more about tokens, check out our [developer docs](https://postmarkapp.com/developer/api/overview#authentication).

### Sending your first email

Sending email with [Postmark](https://postmarkapp.com/) is super easy, steps are the following.

Add `postmark-rails` to your Gemfile and run `bundle install`.

``` ruby
gem 'postmark-rails'
```
## Rails 6-7
Save your Postmark Server API Token to [config/credentials.yml.enc](https://guides.rubyonrails.org/security.html#custom-credentials):

run `rails secret`, then run `rails credentials:edit` and add:

``` yaml
postmark_api_token: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```
Set Postmark as your preferred mail delivery method via `config/application.rb`:

``` ruby
config.action_mailer.delivery_method = :postmark
config.action_mailer.postmark_settings = { api_token: Rails.application.credentials.postmark_api_token }
```

## Rails 3-5
Save your Postmark API token to [config/secrets.yml](http://guides.rubyonrails.org/4_1_release_notes.html#config-secrets-yml).

``` yaml
postmark_api_token: "xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"
```

Set Postmark as your preferred mail delivery method via `config/application.rb`:

``` ruby
config.action_mailer.delivery_method = :postmark
config.action_mailer.postmark_settings = { :api_token => Rails.application.secrets.postmark_api_token }
```

***

**Note**: The `postmark_settings` hash can contain [any options](https://github.com/wildbit/postmark-gem/wiki/Getting-Started) supported by `Postmark::ApiClient`.

After setting it all up, you can send emails like this:

```ruby

class TestMailer < ActionMailer::Base

  def tagged_message
    mail(
      :subject => 'hello',
      :to      => 'sheldon@bigbangtheory.com',
      :from    => 'leonard@bigbangtheory.com',
      :tag     => 'my-tag',
      :track_opens => 'true'
    )
  end

end
```

Next, we will check out [more advanced sending techniques](https://github.com/wildbit/postmark-rails/wiki/Email-sending) and other API features. Check out our wiki pages sidebar for details.

## In case you plan to use multiple server API tokens 

In case you plan to use multiple server API tokens setting preferred mail delivery method via `config/application.rb` might not be sufficient for your needs. What you could do is [send emails with Dynamic Delivery Options](https://edgeguides.rubyonrails.org/action_mailer_basics.html#sending-emails-with-dynamic-delivery-options).

All you would need to do is provide a server API token inside the mailer action like in the following example:

``` ruby
class TestMailer < ApplicationMailer
  def hello
    mail(
      to: 'alice@example.com',
      subject: 'Hello from Postmark',
      delivery_method_options: {
        api_token: '"your-api-token-xxxx-xxxxxxxxxxxx"'
      }
    )
  end
end
```

## More examples

For more advanced examples, we suggest visiting [Postmark Ruby Gem wiki pages](https://github.com/wildbit/postmark-gem/wiki).
