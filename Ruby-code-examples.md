    ‘a’ * 3
    > ‘aaa’
    
    [0, 1, 2] << 3
    > [0, 1, 2, 3]
    [0, 1, 2].push(3)
    > [0, 1, 2, 3]
    # Don’t need parens for a method call
    [0, 1, 2].push 3
    > [0, 1, 2, 3]
    
    # Hash syntax
    { name: ‘Alex’, email: ‘ajm339@cornell.edu’, id: 3 }
    # Sometimes you’ll see code that looks like this (old style)
    { :name => ‘Alex’, :email => ‘ajm339@cornell.edu’, :id => 3 }
    
    # If statement
    if true
      puts 'This is true'
    end
    # Postfix if statement
    puts 'This is true' if true
    puts 'This is false' if false
    
    # Elsif
    if true
      puts 'True'
    elsif false
      puts 'False'
    end
    
    # Creating string arrays
    words = %w(eggs some break to have)
    # Postfix loop
    print(words.pop, ' '') while words.size > 0
    
    # Creating and calling methods
    def add_amount(start, amount = 1)
      # Implicitly returns last expression of function
      start + amount
    end
    add_amount(2)
    > 3
    add_amount(2, 3)
    > 5
    
    # Blocks
    [0,1,2,3].map{ |t| t +1 }
    > [1, 2, 3, 4]
    
    # Multi-line blocks
    [“a”,”b”,”c”].each do |letter|
      puts letter
    end
    > a
      b
      c
    
    k = “aa”
    k.next
    k
    k.next!
    10.times { puts k.next! }
    
    [*(0..9)]
    