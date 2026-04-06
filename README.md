// This pseudocode segment is intended to compute and display
// the cost of home ownership for any number of users
// The program ends when a user enters 0 for the mortgage payment
start
   Declarations
      num mortgagePayment
      num utilities
      num taxes
      num upkeep
      num total
   startup()
   while mortgagePayment not equal to 0
      MainLoop()
   endwhile
   finishUp()
stop

startUp()
   output "Enter your mortgage payment or 0 to quit"
   input mtgPayment
return

mainLoop()
   output "Enter utilities"
   input utilities
   output "Enter taxes"
   input taxes
   output "Enter amount for upkeep"
   input upkeep
   total = mortgagePayment + utilities + taxes + upkeep
   output "Total is ", total
return

finishUp()
   output "End of program"
return


// Corrected Modular Pseudocode for Home Ownership Cost
// Student Name: Brandon Sharpe
// Filename: home_ownership_Brandon Sharpe.txt
// Ensures variable consistency and loop termination

start
   Declarations
      num mortgagePayment
      num utilities
      num taxes
      num upkeep
      num total

   // Step 1: Call startup once to get the first input
   startup()

   // Step 2: Use the while loop to process data
   while mortgagePayment not equal to 0
      mainLoop()
   endwhile

   // Step 3: Call finishUp once at the end
   finishUp()
stop

startup()
   output "Enter your mortgage payment or 0 to quit "
   // Error Fixed: Matched variable name to Declaration (mortgagePayment)
   input mortgagePayment 
return

mainLoop()
   output "Enter utilities "
   input utilities
   output "Enter taxes "
   input taxes
   output "Enter amount for upkeep "
   input upkeep
   
   total = mortgagePayment + utilities + taxes + upkeep
   output "Total is ", total

   // Error Fixed: Added missing input to allow the user to quit or continue
   output "Enter your next mortgage payment or 0 to quit "
   input mortgagePayment
return

finishUp()
   output "End of program"
return
