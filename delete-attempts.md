Welcome to the Advanced-Train-Schedule wiki!


// Trial & Error:
    // Can add to db so permissions seem to be working

                
    //  WARNING DON'T DO THE NEXT LINES IT DELETES ALL THE DATA !!!!!!!!!!!!!!!!!!
                // database.ref(selectedKey).remove()   // don't do this is deletes all the data
                  // database.ref(selectedKey).remove()   // don't do this is deletes all the data
                   // database.ref().child(selectedKey).set(null);  // don't do this is deletes all the data
                

    // Other failed tests and any error messages or other information:

                  // this does nothing.  if done in the console log it gets a promise but does not actually delete the data
                  // database.ref("advanced-train-schedule/" + selectedKey).set(null);  

                  // Query.on failed: Was called with 1 argument. Expects at least 2.
                  //database.ref().on(selectedKey).remove(); 
