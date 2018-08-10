# Service object
---

## Rules
### Always call service object, by `call` method

```ruby
class Service
  def call
    puts 'hello'
  end
end

Service.new.call
```
---
### Keep `call` simple and readable, describe its story by methods name

```ruby
class Service
  def call
    set_as_completed or cancel
  end
end
```
---
### Consider wrapping call methods in transactions

>  Sometimes when multiple steps are involved to fulfill the responsibility of a service object, it might be a good idea to wrap the steps in a transaction, so that if any of the steps fails, we can always rollback the changes made in previous steps. (2)

*USE TRANSACTION ONLY FOR DB OPERATIONS*

---

```ruby
class Service
  def call
    ActiveRecord::Base.transaction do
      assign_line_items
      calcuate_totals
      set_as_completed or cancel
    end
  end
end
```

---

### Return result object as struct
 
```ruby
Result = Struct.new(:success, :value) do
  def success?
    success
  end

  def failure?
    !success
  end
end

Result.new(true, "Message sent!")
```
---

### Always call service with params object, by `call` method and pass dependencies to `initialize`

```ruby
class Service
  def initialize(facebook_adapter: FacebookAdapter.new)
    @facebook_adapter = facebook_adapter
  end
  
  def call(params)
    if @facebook_adapter.send_message(params[:user_id, params[:message])
        Result.new(true, "Message was sent")
    else
        Result.new(false, "Some error occured")
    end
  end
end

Service.new.call(123, "Please try Spree Commerce if you need good ecommerce framework")
```

---

### Use `private`. Usually only `initialize` and `call` should be public.

---

### Include `ServiceObject` module.

---
## ChainIt 
https://github.com/tier-tools/chainit
```ruby
class UserUpdater
  def call
    ChainIt
      .chain { FindUser.call(1) }
      .chain { UpdateUser.call(email: 'user@example.com') }
      .chain { p :success}
      .result
  end
end
```
---


## ServiceObject module

---

### Concern

```ruby
module ServiceObject
  extend ActiveSupport::Concern

  module ClassMethods
    def call(*args)
      new.call(*args)
    end
  end

  def call
    raise NotImplementedError
  end
end
```

---

### Call shortcut
`Service.call(args)` instead of `Service.new(args).call`. 

---

### Raise exception on call if not defined

Call method is important. Really.

---

### Shared examples

```ruby
shared_examples_for "service object" do
  it { expect(subject.call).to_not raise_error }
end
```


---

## Links
1. [The Power of Interfaces in Ruby - Shiroyasha](http://shiroyasha.io/interfaces-in-ruby.html)
2. [Essential RubyOnRails patterns — part 1: Service Objects](https://medium.com/selleo/essential-rubyonrails-patterns-part-1-service-objects-1af9f9573ca1)
3. [A Case For Use Cases - We build Envato](https://webuild.envato.com/blog/a-case-for-use-cases/)
4. [Struct inheritance is overused - The Pug Automatic](https://thepugautomatic.com/2013/08/struct-inheritance-is-overused/)
5. [The 3 Tenets of Service Objects in Ruby on Rails – Hacker Noon](https://hackernoon.com/the-3-tenets-of-service-objects-c936b891b3c2)
6. [Chain service objects like a boss – Benjamin roth – Medium](https://medium.com/@apneadiving/chain-service-objects-like-a-boss-35d0b83606ab)
