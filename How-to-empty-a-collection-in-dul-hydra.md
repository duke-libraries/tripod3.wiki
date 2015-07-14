This can be very useful. From inside the dul-hydra directory:    

    $ rails c
    > col = Collection.find("changeme:NNN")
    > col.items.each { |i| i.components.each { |c| c.destroy }; i.reload; i.destroy }
