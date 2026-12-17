# SAVR showcase talk

About two minutes. Keep the poster on display for the whole talk. The three speaking parts below are suggested handoffs.

### Alex Wei · Point to the store map and the three shopper profiles

“Imagine you’re shopping for dinner. One store has a great price on yogurt, but you still need four other things. Is it actually the cheaper trip? That’s the question we built SAVR around. A budget shopper can compare the whole list. Someone short on time can change quantities in chat. Someone cooking for a family can skip the ingredients they already have. The map on the left is from our original design. This semester we focused on what happens after you pick your stores.”

### Aashir Javed · Point to the chat receipt and the flyer screenshots

“Here’s an actual edit from the iPhone simulator. I asked the assistant to change the apples from four to six, remove bread and add bananas. It changed the apples and removed the bread, but it skipped the bananas. The receipt shows the two changes that actually reached the saved list. I tapped Undo and checked that the server had restored the original items and quantities.

“The same idea applies to flyers. Here I picked the $4.50 yogurt, reviewed where it would go and confirmed the save. I then checked that it appeared in the destination list. Across these features, 18 checks passed against saved development backend data.”

### Peter Forbes · Point to the architecture, then the basket and results

“We kept the shopping screens in React and used Capacitor to run them on mobile. Lists and offers come from the backend. An active shopping trip stays on the device so a shopper can close the app and pick up where they left off.

“Look at this five-item basket. No Frills came to $19.79 and Sobeys came to $27.81. That’s an $8.02 difference on these saved prices. A store missing a price can’t win by looking cheaper. We also passed 43 focused automated tests. One lesson for us was that a convincing chat reply is easy to mistake for a successful edit. Reading the list back let us show exactly what happened. Next we want to flag skipped requests more clearly, verify the flows on physical phones and give shoppers a chance to review a retailer cart.”
