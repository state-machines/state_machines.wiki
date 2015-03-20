# FAQ and Gothchas

## `after_transition` 

### `:on` vs. `:this => :that`

From the examples, it may be tempting to think that `:on` is a shortcut for `all => :that`, but in fact it is an identifier for the event called, *not* state transition identifiers. 

Given you want to `:process_payment` upon a transition to state `:paid`:

```ruby

# Good:
after_transition all => :paid, do: :process_payment

# Bad (won't work):
after_transition on: :paid, do: :process_payment
```


 