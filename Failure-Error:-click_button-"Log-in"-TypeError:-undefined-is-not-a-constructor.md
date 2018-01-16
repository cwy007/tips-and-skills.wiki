```terminal
✘ cwy@MPro ⮀ ~/shine ⮀ ⭠ master± ⮀ rails spec SPEC=spec/features/customer_search_spec.rb
/Users/chanweiyan/.rvm/rubies/ruby-2.4.2/bin/ruby -I/Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/rspec-core-3.7.1/lib:/Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/rspec-support-3.7.0/lib /Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/rspec-core-3.7.1/exe/rspec spec/features/customer_search_spec.rb

Randomized with seed 42698

Customer Search
  Search by Name (FAILED - 1)

Failures:

  1) Customer Search Search by Name
     Failure/Error: click_button "Log in"

     Capybara::Poltergeist::JavascriptError:
       One or more errors were raised in the Javascript code on the page. If you don't care about these errors, you can ignore them by setting js_errors: false in your Poltergeist configuration (see documentation for details).

       TypeError: undefined is not a constructor (evaluating 'Object.assign({}, merged, opt)')
       TypeError: undefined is not a constructor (evaluating 'Object.assign({}, merged, opt)')
           at http://127.0.0.1:53398/packs-test/customers-5ee104f05c09bed14471.js:25247
           at :0 in reduce
           at http://127.0.0.1:53398/packs-test/customers-5ee104f05c09bed14471.js:25247 in combine
           at http://127.0.0.1:53398/packs-test/customers-5ee104f05c09bed14471.js:25097
           at http://127.0.0.1:53398/packs-test/customers-5ee104f05c09bed14471.js:20 in __webpack_require__
           at http://127.0.0.1:53398/packs-test/customers-5ee104f05c09bed14471.js:17126
           at http://127.0.0.1:53398/packs-test/customers-5ee104f05c09bed14471.js:20 in __webpack_require__
           at http://127.0.0.1:53398/packs-test/customers-5ee104f05c09bed14471.js:59958
           at http://127.0.0.1:53398/packs-test/customers-5ee104f05c09bed14471.js:20 in __webpack_require__
           at http://127.0.0.1:53398/packs-test/customers-5ee104f05c09bed14471.js:63
     # /Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/poltergeist-1.17.0/lib/capybara/poltergeist/browser.rb:384:in `command'
     # /Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/poltergeist-1.17.0/lib/capybara/poltergeist/browser.rb:200:in `click'
     # /Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/poltergeist-1.17.0/lib/capybara/poltergeist/node.rb:19:in `command'
     # /Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/poltergeist-1.17.0/lib/capybara/poltergeist/node.rb:133:in `click'
     # /Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/capybara-2.17.0/lib/capybara/node/element.rb:143:in `block in click'
     # /Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/capybara-2.17.0/lib/capybara/node/base.rb:85:in `synchronize'
     # /Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/capybara-2.17.0/lib/capybara/node/element.rb:143:in `click'
     # /Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/capybara-2.17.0/lib/capybara/node/actions.rb:61:in `click_button'
     # /Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/capybara-2.17.0/lib/capybara/session.rb:808:in `block (2 levels) in <class:Session>'
     # /Users/chanweiyan/.rvm/gems/ruby-2.4.2/gems/capybara-2.17.0/lib/capybara/dsl.rb:50:in `block (2 levels) in <module:DSL>'
     # ./spec/features/customer_search_spec.rb:51:in `block (2 levels) in <top (required)>'

Top 1 slowest examples (3.49 seconds, 98.5% of total time):
  Customer Search Search by Name
    3.49 seconds ./spec/features/customer_search_spec.rb:45

Finished in 3.55 seconds (files took 1.84 seconds to load)
1 example, 1 failure

Failed examples:

rspec ./spec/features/customer_search_spec.rb:45 # Customer Search Search by Name

Randomized with seed 42698

```

## 解决方法
```js 
//shine/app/javascript/packs/customers.js
//添加这一行

import "babel-polyfill";

```
## 参考链接
[1] https://github.com/babel/babel-brunch/issues/59

[2] https://forums.pragprog.com/forums/448/topics/15736