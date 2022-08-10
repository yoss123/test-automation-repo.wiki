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

### Debugging via terminal (byebug)
To debug via terminal we need to install byebug with the next command "gem install byebug" running it from the project directory.

Now we need to add in our code a requirement for "byebug" and breakpoints like in the next example:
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
require 'byebug'
require 'rspec'
require_relative './dog'

describe Dog do
   describe '#bark' do
      it 'returns the "Woof!"' do
         dog=Dog.new
         byebug
         expect(dog.bark).to eql('Woof!')
      end
   end
end
```

Then we run the test file:<br>
rspec spec/controllers/dog_spec.rb

Then in the prompt we can see the object values by printing the object name, for example: dog<br>
we can also call methods by printing them, for example: dog.bark<br>
we can skip to the next line with 'n' (like f8 when debugging Java/Python)<br>
we can step into a function in the current line with 's' (like f9)<br>
we can continue running until the next breakpoint with 'c' (like f9)<br>
we can continue running to the end (skipping breakpoints) with 'c!'<br>
To exit the debug mode we simply print "exit()"