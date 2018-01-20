## 1. super 定义
From the (rather old) pickaxe book (AKA `Programming Ruby`):

>When you invoke super with no arguments, Ruby sends a message to the current object's parent, asking it to invoke a method of the same name as the current method, and passing it the parameters that were passed to the current method.

## 2. 示例

So given this:

```ruby
class C
  def m(x)
    puts x
  end
end
class D < C
  def m(x)
    super
  end
end
D.new.m(6)
```

you'll see 6 because the x argument to `D#m` is implicit in the super when you don't supply any explicit arguments for the parent version of m.

Add an argument to the `MyTest#my_module_method` definition and you'll see something.

## 参考链接
https://stackoverflow.com/questions/36299445/how-does-serializable-hash-super-gets-the-options-defined-in-my-overridden-metho

## 问题来源

Rails, Angular, Postgres, and Bootstrap 2nd.pdf

```ruby 
class CustomerDetail < ApplicationRecord
  self.primary_key = 'customer_id'

  def cardholder_id
    self.customer_id
  end

  def serializable_hash(options=nil)
    super.merge({ cardholder_id: cardholder_id })
  end
end

```