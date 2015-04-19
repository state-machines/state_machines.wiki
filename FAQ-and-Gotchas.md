# FAQ and Gothchas

## `transition`

### Will `:if` and `:unless` accept an array?

Yes, even though there aren't examples in the readme, an array is valid input.  @see [branch#matches_conditions?](https://github.com/state-machines/state_machines/blob/master/lib/state_machines/branch.rb#L177)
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

### Will `:do` accept an array?

Yes, even though there aren't examples in the readme, an array is valid input.

Given you want to `:process_payment` and `:notify_paid` upon a transition to state `:paid`:
```ruby
after_transition all => :paid, do: [:process_payment, :notify_paid]
```

 