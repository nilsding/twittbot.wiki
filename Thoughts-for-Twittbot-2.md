I've been thinking about rewriting Twittbot from the ground up (again).  This
page is just a collection of the thoughts which should get addressed with the
rewrite.

## Testing

Since its creation (February 2015), there were no tests for this gem and there
were no attempts to add tests to the existing codebase.  This needs to change.

In addition, there is currently no possibility to write tests for the bot (I
mean theoretically you _could_, but it would get messy quite quickly).  The
rewrite should address that by adding test helpers (this includes mocking
interactions with Twitter) to the gem.

## Use classes instead of DSLs

I think it is better if Twittbot used classes with some helpers instead of the
block-based DSL.  This would also assist a lot with testing.

In the end this will probably look something like this:

```ruby
class Greeter < Twittbot::BotPart
  HELLO_REGEXP = /(^|\s)h([ea]llo|i)(\s|$|[!.])/i.freeze

  # On a mention, if the tweet text matches this wild regexp, reply with a
  # random greeting stored in the db
  on :mention, if: ->(tweet) { tweet.text =~ HELLO_REGEXP }
  def greet_back(tweet)
    # Reply to the user who mentioned
    reply(Greeter::Greetings.sample, reply_all: true)
  end
  
  # On a mention if no other `if:` conditionals match, reply with a random
  # reply stored in the db
  on :mention
  def random_reply(tweet)
    # Reply to the user who mentioned
    reply(Greeter::RandomReplies.sample, reply_all: true)
  end
  
  # Reply to an user you see in your timeline if the regexp matches
  on :tweet, stream_type: :user, if: ->(tweet) { tweet.text =~ HELLO_REGEXP }
  def greet(tweet)
    reply(Greeter::Greetings.sample, reply_all: true)
  end
  
  # Direct message command only for admins
  command :add_greeting
  def add_greeting(args, user)
    Greeter::RandomReplies.create(text: args)
    
    # Give the admin a confirmation via DM
    reply("Added a new reply!")
  end
  
  # Direct message command for everyone
  command :follow, admin: false
  def followback(args, user)
    follow user
  end
end
```

This may be subject to change.

It would be neat if there's a more-or-less automated tool for migrating old
BotParts to the new class form, but it's not required.

## Use Rake tasks for `twittbot cron`

Since version 0.4.0 Twittbot has support for tasks, somewhat similar to Rake.
The rewrite should use Rake directly as it is way more powerful than what
Twittbot currently has (and also possibly more free from bugs).

The `cron` command could be renamed to `do` (with an alias in place that screams
"DEPRECATION" at the user), so invoking a task from the shell looks like
`twittbot do generate_tweet`.

## Store the configuration inside a database

Configurations for the bot and BotParts should be stored inside a database and
separated.  While YAML files are neat and everything, I sometimes encountered
persistence problems.  Also, there is a bug in the configuration saving code
that sometimes adds the `access_token`s inside a BotPart's config when running
`twittbot auth`, resulting in inability to connect to the user stream.

While adding a database just for the configuration seems to be a bit too much,
Twittbot 2 should also allow bot developers to create migrations for their
needs.

The tables for the configuration of the bot and BotParts (and possibly some
other internals) will be prefixed with `twittbot_`.  Any attempt to
create/modify/drop a table with this prefix inside the bot's code will raise an
error.  The internal tables will have their own schema migration history.

I will go over my bots and their different use-cases to settle on a schema for
those prefixed tables which should work well enough.

## More documentation including guides

Twittbot barely has any usage documentation (only API docs) and no guides.  To
make the start of a bot easier, we should document everything (including API)
and create guides (e.g. how to generate new BotParts, create DB migrations and
models, how to test your bot).  This will probably be the most time-consuming
part of the rewrite.

## Support for other platforms / Plug-ins as gems

It would be really awesome to also have support for other (bot) platforms (e.g.
Telegram, IRC, GNU Social).  This could be realised by adding plug-in
facilities.  Those plug-ins can be packaged as gems and then added to the bot by
simply adding the needed plug-ins as to the `gems.rb`.

With a plug-in facility, the `twittbot` gem could be reduced to the following:

- template instanciator (`twittbot new`)
- bot lifecycle management (including but not limited to managing platform
  plug-ins, starting the bot, running tasks, maybe also database stuff)

The actual Twitter functionality would then be implemented in another gem, e.g.
`twittbot-platform-twitter` (naming TBD).  This gem will be listed in the
`gems.rb` in the default template.

Of course, this would need also need a (complete) change of how BotParts will
work.
