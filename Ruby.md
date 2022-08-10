[Ruby's tutorial for beginners](https://www.youtube.com/watch?v=8wZ2ZD--VTk&t=4s)

[RSpec's tutorial](https://www.youtube.com/watch?v=K6RPMhcRICE&list=PLr442xinba86s9cCWxoIH_xq5UE9Wwo4Z)

Example 1:
```ruby
# dog.rb
class Dog
  def bark
    "Woof!"
  end
end
```
```ruby
# dog_spec.rb
require 'rspec'
require_relative './dog'

describe Dog do
   describe '#bark' do
      it 'returns the "Woof!"' do
         dog=Dog.new
         expect(dog.bark).to eql('Woof!')
      end
   end
end
```