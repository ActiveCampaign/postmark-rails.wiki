Getting started with [Postmark](https://postmarkapp.com/) is very easy. In order to start using the full potential of Postmark Rails Gem, you will need to:

* [Signup for a new account](https://account.postmarkapp.com/sign_up)
* Retrieve a **Server API token**, from one of the servers you created in your account
* Retrieve an **Account API token** (optional)
* Create a [sender signature](https://account.postmarkapp.com/signatures/new)

Account API token is needed only for admins, for managing account details like domains, signatures, etc.
To read more about tokens, check out our [developer docs](https://postmarkapp.com/developer/api/overview#authentication).

### Sending your first email

Sending email with [Postmark](https://postmarkapp.com/) is super easy, check out the following code example.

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
