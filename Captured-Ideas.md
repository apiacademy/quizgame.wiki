# Captured Ideas on the Domain

## Quiz
Quizzes have: 
 - questions
 - names
 - descriptions
 - associated media
 - tags/categories
 - difficulty rating
 - private/public flag
 - access model?
 - authors/editors, etc.

### questions 
questions have: 
 - choices, 
 - correct answers, 
 - description, 
 - attached media
 - type (multiple-choice and others -- might change the model)
 - order (one might bve random)

### players
players have: 
 - names
 - avatar
 - scores
 - unique identifier (possibly)
 - history (of all actions)

### teams
 - names
 - members (players)
 - team score
 - team captain
 - structure
 - avatar/mascot
 - description
 - handicap

### organizations
 - name
 - description
 - teams
 - players
 - authors (for editing) who can edit/author quizzes for this org?

### quiz master (at game time)
quiz master does:
 - administer the quiz
 - start quiz
 - skip questions
 - correct answers/override results
 - pause the game (in the middle of a question)

### quiz agent
player uses quiz agent to interface with the game:
 - record user choices
 - send them to the server
 - provide feedback 
   - your current score, 
   - standings, 
   - right/wrong answer flag
   - playing media, showing images
   - is it the agent that makes the buzz sound? or does the server provide that?
 - deal with server responses
 - make a request on player's behalf (help, hint, remove a wrong answer, etc.)
  
### other stuff
 - time allotted
 - media categories
 - show Q first (without timer) then "kick off timer" to start answer process
 - helpers, hints, aids, push button to remove one or more choices or get a hint?
 - could you add a new event w/o redeploying the app? (talk about how to design clients)

### event model
 - answered too late
 - answer right
 - answer wrong
 - server provides default, client can override it
 - question start/finish
 - # of answers changes over time (choice list starts to diminish over time, might affect scoring)

### stats model
 - teams standings
 - season
 - brackets
 - elimination
