This wiki page lists some Ruby gems that have an equivalent [Crystal Shard](https://crystalshards.org/).
(Some crystal shards are a 1:1 port, while others are only inspired by Ruby gems or frameworks.)

<!--
NOTE: When editing this Wiki page, you may want to use VS Code with
the Prettier and "Markdown All in One" extensions, so that the column widths
will be automatically aligned.
-->

## Web Applications

| Ruby Gem                               | Crystal Shard                                                                                                                                                                                                                                                                                   |
| -------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| rails                                  | [lucky](https://github.com/luckyframework/lucky) ([website](https://luckyframework.org/)), [amber](https://github.com/amberframework/amber) ([website](https://amberframework.org/))                                                                                                            |
| sinatra                                | [kemal](https://github.com/kemalcr/kemal) ([website](https://kemalcr.com/)), [runcobo](https://github.com/runcobo/runcobo) ([website](https://runcobo.github.io/docs/))                                                                                                                                                                                                                    |
| activerecord                           | [luckyframework/avram](https://github.com/luckyframework/avram) [Granite](https://github.com/amberframework/granite) [Jennifer](https://github.com/imdrasil/jennifer.cr)                                                                                                                                                                                                                                |
| active_model_serializers               | [CrSerializer](https://github.com/Blacksmoke16/CrSerializer)                                                                                                                                                                                                                                    |
| actionmailer                           | [luckyframework/carbon](https://github.com/luckyframework/carbon) (Supports: SendGrid, AWS SES. [Postmark issue](https://github.com/luckyframework/carbon/issues/28))                                                                                                                           |
| rake                                   | [lucky_cli](https://github.com/luckyframework/lucky_cli)                                                                                                                                                                                                                                        |
| devise                                 | [luckyframework/authentic](https://github.com/luckyframework/authentic)                                                                                                                                                                                                                         |
| attr_encrypted                         | *[(pending)](https://github.com/luckyframework/avram/issues/279)*                                                                                                                                                                                                                               |
| devise-pwned_password                  | [lucky_have_i_been_pwned_validator](https://github.com/watzon/lucky_have_i_been_pwned_validator)                                                                                                                                                                                                |
| sidekiq                                | [sidekiq.cr](https://github.com/mperham/sidekiq.cr), [mosquito](https://github.com/mosquito-cr/mosquito)                                                                                                                                                                                          |
| Sidekiq Pro, Enterprise                | *[(pending)](https://github.com/mperham/sidekiq.cr#upgrade)*                                                                                                                                                                                                                                    |
| sidekiq-batch                          | *(pending)*                                                                                                                                                                                                                                                                                     |
| shrine                                 | [shrine.cr](https://github.com/jetrockets/shrine.cr) (Supports Memory, FileSystem and S3 stores.)                                                                                                                                                                                    |
| raven-ruby (Sentry.io)                 | [raven.cr](https://github.com/Sija/raven.cr). Very active and used in production. Supports: Lucky, Kemal, Amber, Sidekiq.cr. Resources: [Sentry forums post](https://forum.sentry.io/t/sdk-for-crystal-language/1045), [Blog post](https://sija.pl/en/notes/crystal-error-tracking-with-sentry) |
| stripe                                 | [stripe.cr](https://github.com/confact/stripe.cr)                                                                                                                                                                                                                                               |
| openapi                                | [open_api.cr](https://github.com/repomaa/open_api.cr), [swagger](https://github.com/icyleaf/swagger)                                                                                                                                                                                            |
| rswag                                  | *(pending)*                                                                                                                                                                                                                                                                                     |
| json-schema                            | *[(pending)](https://github.com/crystal-community/crystal-libraries-needed/issues/75)*                                                                                                                                                                                                          |
| activeadmin, administrate, rails_admin | *(pending)*                                                                                                                                                                                                                                                                                     |
| hana (JSON Patch)                      | [json-tools](https://github.com/impatienttraveller/json-tools)                                                                                                                                                                                                                                  |
| rack-attack                            | [defense](https://github.com/defense-cr/defense), [limiter](https://github.com/kostya/limiter) (generic limiter, doesn't know about requests or IP addresses)                                                                                                                                                                                     |
| rack-rewrite                           | [Specify fallback routes in Lucky, etc.](https://luckyframework.org/guides/http-and-routing/routing-and-params#fallback-routing)                                                                                                                                                                |
| bad_word_detector                      | *(pending)*                                                                                                                                                                                                                                                                                     |
| json / oj                              | [any_hash](https://github.com/Sija/any_hash.cr)                                                                                                                                                                                                                                                 |
| jbuilder                               | [jbuilder](https://github.com/shootingfly/jbuilder)                                                                                                                                                                                                                                             |


## Image Processing, Barcodes, QR Codes


| Ruby Gem           | Crystal Shard                                                                           |
| ------------------ | --------------------------------------------------------------------------------------- |
| minimagick         | [stumpycr](https://github.com/stumpycr), [imgkit](https://github.com/Hentioe/imgkit.cr) |
| chunky_png         | [stumpy_png](https://github.com/stumpycr/stumpy_png)                                    |
| rqrcode            | [qrcode_img.cr](https://github.com/Hentioe/qrcode_img.cr) (libqrencode wrapper)         |
| barby, pdf417      | *(pending)*                                                                             |
| phashion, imatcher | [flexo](https://github.com/pschulze/flexo)                                              |


## Debugging

| Ruby Gem     | Crystal Shard                                                                                                                                      |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------- |
| irb          | [icr](https://github.com/crystal-community/icr)                                                                                                    |
| byebug | [amber/crystal-debug](https://github.com/amberframework/docs/blob/master/examples/crystal-debug.md) |

## Testing, Linting

| Ruby Gem                | Crystal Shard                                                                                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| rubocop                 | [ameba](https://github.com/crystal-ameba/ameba), [`crystal tool format --check` (built-in)](https://crystal-lang.org/reference/guides/writing_shards.html#coding-style)                                                                                                                                |
| rspec                   | [Spec (built-in)](https://crystal-lang.org/api/Spec.html), [spectator](https://github.com/icy-arctic-fox/spectator), [extend-spec](https://github.com/clouw/extend_spec) |
| rspec-mock, mocha       | [mocks.cr](https://github.com/waterlink/mocks.cr)                                                                                                                               |
| vcr                     | [vcr.cr](https://github.com/spoved/vcr.cr)                                                                                                                                      |
| capybara                | [luckyframework/lucky_flow](https://github.com/luckyframework/lucky_flow)                                                                                                       |
| selenium-webdriver      | [selenium-webdriver-crystal](https://github.com/ysbaddaden/selenium-webdriver-crystal)                                                                                          |
| puffing-billy           | *(pending)*                                                                                                                                                                     |
| webmock                 | [webmock.cr](https://github.com/manastech/webmock.cr)                                                                                                                           |
| timecop                 | [timecop.cr](https://github.com/waterlink/timecop.cr)                                                                                                                           |
| factory_bot             | [luckyframework/avram](https://github.com/luckyframework/avram) ([Creating Test Data (Guide)](https://luckyframework.org/guides/database/testing))                              |
| faker                   | [faker](https://github.com/askn/faker)                                                                                                                                          |
| json-schema-faker (NPM) | *(pending)*                                                                                                                                                                     |
| simplecov               | [crystal-coverage](https://github.com/anykeyh/crystal-coverage)                                                                                                                 |
| minitest               | [minitest.cr](https://github.com/ysbaddaden/minitest.cr)                                                                                                                 |

## Documenting

| Ruby Gem                | Crystal Shard                                                                                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| rdoc                 | [documentation (built-in)](https://crystal-lang.org/reference/syntax_and_semantics/documenting_code.html) [`crystal docs`](https://crystal-lang.org/reference/man/crystal/#crystal-docs) |
| yard                 | [crodoc](https://github.com/watzon/crodoc) |

## CLI app


| Ruby Gem                | Crystal Shard                                                                                                                                                                   |
| ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| docopt.rb | [docopt.cr](https://github.com/chenkovsky/docopt.cr) |
| paint | [Colorize (built-in)](https://crystal-lang.org/api/Colorize.html)

## PDFs / Document Processing

* [pdf.cr](https://github.com/marceloboeira/pdf.cr) *(POC, inactive)*
* [crystal-libraries-needed issue](https://github.com/crystal-community/crystal-libraries-needed/issues/40)
* [HexaPDF port might be possible](https://twitter.com/_gettalong/status/1173668097317908481)


# More Crystal Resources

* [CrystalShards.org](https://crystalshards.org/)
* https://github.com/veelenga/awesome-crystal
* https://github.com/andrewmcodes/awesome-lucky
