_This FAQ is work in progress. Feel free to add more questions and answers!_

## General 

- **Can axlsx read existing xlsx files?**
  * No, axlsx can only generates xlsx files. Have a look at [rubyXL](https://github.com/weshatheleopard/rubyXL) instead.

- **I'm migrating from axlsx, and now my application is raising "NameError: uninitialized constant Axlsx". What's wrong?**
  * Between version 2.0.1 and 3.0.1, the gem didn't have a Ruby file with the same name as the gem (i.e. `caxlsx.rb`) which would be loaded when the gem was `require`d. [That file was added for version 3.0.1.](/caxlsx/caxlsx/pull/3) To make this error go away, either update to a more recent version (>= 3.0.1 should be OK) or add a `:require` option to your gemfile line: `gem 'caxlsx', :require => 'axlsx'`


## Styling

- **Is there an easier way to apply styles, especially borders?**
  * Have a look at [axlsx_styler](https://github.com/axlsx-styler-gem/axlsx_styler).

- **How can I create right-to-left documents?**
  * Use `my_worksheet.sheet_view.right_to_left = true` (see [#97](https://github.com/caxlsx/caxlsx/issues/97)).