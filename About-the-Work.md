**First Week**

I was asked to program the card game "War" to further test my Java programming skills. I started coding late in the afternoon of my first day and finished it on the second day. Submitted it on the third day and got the evaluations. I got 91% for it. They told me I should make it more OOP and objects should be not "dependent" on other objects as much as possible. For example the class Card depends on two enums and that would mean it cannot be used in another way, it can only be used to card games that use the cards A to King and the four classic suits.

Below is a snippet of the toString() method.

    @Override
    public String toString() {
        StringBuilder temp = new StringBuilder(10);
		
        switch(suit){
            case CLUBS: temp.append("C"); break;
            case SPADES: temp.append("S"); break;
            case HEARTS: temp.append("H"); break;
            case DIAMONDS: temp.append("D"); break;
            default: break;
        }
        //other code here
    }

After that, I was asked to do a simulator of the game Solitaire. This proved to be a daunting task.

**Second Week**

I went to Elbi on the 6th and 7th days to process my midyear registration. I resumed work on the 8th day. Then, I realized that printing the tableaus of the Solitaire cards on the board is very tricky. Good thing, I managed to solve it.

I read on strategies about playing Solitaire by James Yates in chessandpoker.com wherein he enumerated 9 rules in winning Klondike Solitaire. I made it as my guide in implementing my simulator. I was able to finish two of the rules by the 10th day

**Third Week**

Because of a sudden burst of motivation, I was able to fully-implement it by the 11th day. I presented it to three senior programmers and they found out some bugs in my code so they asked me to address it and present it to them again.

Their main comment was I use too many classes that does the same thing, over abstraction. For example, I have WastePile, Tail, and Deck that do the same thing but have their own classes.

By the 13th day, my supervisor gave me the details of creating an API for a fuzzy name searching tool. I was able to finish the proposal by the 15th day.

**Fourth Week**

While I was waiting for the approval of the proposal, my supervisor gave me a task in the meantime. I was tasked to create a temp id generator for one of their projects but it has some quirks like the serial id needs to get reset to 000 by 12am.

On the 17th day, the president of the company asked some questions about my proposal so I needed to revise my proposal. I finished the revised proposal on the same day. The next day, I received the approval of president. I, then started, working on it immediately because my stay with the company ends on the 21st day.

**Fifth Week**

On the 21st day, I asked my supervisor if I can get some extension and they gladly told me I can. The next day, I was able to complete the bare bones API and present it to my supervisor and the president.

We ran it on 100,000 sample data and it was fast but was inadequate when it comes to fuzzy searching names of Chinese origin.

On the 22nd day, my supervisor talked to the HR head and VP. They called me to the HR's office. I was very happy because they were pleased with my outputs and work ethic so they wanted to invite me to join their company.