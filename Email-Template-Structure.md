## Part with no slices

    div, table, tbody, tr, td
      table, tbody, 
        tr (slice)
          td (the content)

## Part with row slices

    div, table, body, tr, td
      table, tbody, 
        tr, td, table, tbody,    # needed?
          tr (slice1)     	
            td (the content)
          tr (slice 2)
            td 


## Part with 1 row of two column slices

    div, table, body, tr, td
      table, tbody, 
        tr, td, table, body,     # needed?
          tr, td, table, tbody,  # needed?
            tr
              td (content 1)
              td (content 2)
