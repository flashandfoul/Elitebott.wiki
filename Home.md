Welcome to the Elitebott wiki!

Check us out on 
https://github.com/flashandfoul/elitebott
XXX_5M1L3YR0B0B0TXD_XXX

	
The Magpie bot is a very good place to start, basically we will have a main class, we can call it EpicBot or something of the like, and helper methods within the main class with the goal of getting a response. Here are some methods that we will need


MAIN BOT CLASS
public static String getResponse(String statement) - main method that will be called, get response has several stages (in order from highest priority to lowest priority):

Run the inConversation method to determine if the user and computer are already talking about something, if they are then find the currently active conversation and keep it going, it’s rude to stray from a conversation.
Run the remember method
Search for HIGH PRIORITY keywords, aka keywords that deserve an immediate response, we can use a word document called “high_priority.txt” or something like that, which will contain the keyword and then something to respond to that keyword with. Words with the high priority designation should be very specific words that elicit only one response. We will use a findKeyword method for this, which will be very similar to the one in the magpie lab. We will modularize this function to a helper function called findHighPriority.
Search for simple verb and object structures. This will search for and handle phrases similar to the Magpie Lab #4, in a similar manner as the example below:
H: I really want to go skydiving
C: What about to go skydiving makes you really want it?
For this, we need a specific method devoted to finding phrases in patterns like this, we can designate it as findSimpleSentenceStructure. This method should only be called if the sentence is simple enough that it won’t completely break the syntax and should include check-safes to make sure that the sentence makes sense before it returns.
5.	Search for LOW PRIORITY keywords in a very similar manner to the high priority ones, with a pre documented response recorded in a document called “low_priority.txt”
6.	Find a non-committal response, these can be grouped into a few more categories as well, so check the documentation for the getNonCommitalResponse.
7.   Decide whether or not to add the user’s name to the end of the response and, if so, add it. Use the method maybeAddName.

NOTE: the method calls for the next part of the getResponse method MUST be done inside of the previous method call since each of these methods is expected to return a string. For example, if no high priority Strings are found, then in order to return a String, the findHighPriority method makes a call to the next method: findSimpleSentenceStructure


public static String findHighPriority(String statement) and public static String findLowPriority(String statement)

These methods are pretty simple, it uses a while loop to read a word document using a Scanner object, searching for matching keywords. If a keyword is found, then it looks at the response for that keyword, which should be immediately after that. The Scanner object recognizes any whitespace as a break between words, so the entries into the document should go like this. 
	
	Keyword	Response_seperated_by_underscores_instead_of_spaces
	die		Why_would_you_do_that?

Basically, we can enter hundreds of words into the document, and use the scanner object to skip over the responses by using modulus (%) and only searching for the even words. If we get a match using the findKeyword method, then we can look at the String which is immediately after that match, which will be the resulting phrase we want to return. 

NOTE: Some of the High Priority words will be keywords for conversation starters, if this triggers a response, then we should have a default response specifically designed to start a conversation. For example if we have a conversation about cars initialized, then the response to car would be:
	Car	START_CONVERSATION_CARS
If the response includes the keywords “START CONVERSATION” then have it start the conversation under that specific keyword. See the conversation class for more info. Each conversation will be able to handle the response if it is elicited.

After we have the phrase, we should replace all of the underscores with spaces, and then the phrase should be good to return. If we never hit the phrase, we should call the next method: for high priority the next method is findSimpleSentenceStructure, and for low priority it is getNonCommitalResponse.

NOTE: Although I guess whoever makes these methods gets to determine what is low priority versus high priority, high priority should be reserved for specific words which elicit specific responses every time, versus general nouns that could have a slew of possible responses.

public static void remember(String statement)
If the user enters something like, “My name is …” or “My social security number is …” the bot will remember that and use it later. For example, it could randomly add the name to its responses. “Why would you do that, Gavin?”

This method will run for every statement before any other method.

public static String findSimpleSentenceStructure(String statement)
See the description of this method in the getResponse method, basically you need to identify basic sentence structures and return a basic response to them by rephrasing the words they gave you, but you should always check to make sure it makes sense

public static String getNonCommitalResponse(String statement)
This is probably the most important and most difficult method. As I see it, we can take this response multiple ways. This method is very important because a user will not be nice and enter very easy things to respond to, and our bot has to be adaptable and ready to respond. Firstly if we truly in a pickle and have no way to respond, then we can try starting a conversation with our bot. To start any conversation, we will use a new class, the Conversation class. If we don’t want to start a conversation at this point (we can make it randomly choose between starting a conversation or going into something else, or if there aren’t any conversations to start) we can have it ask a question and remember the answer with the getQuestion method, ask it about an usually complicated word in the statement it just asked with the complicatedWordRemember, or get a randomly positive or negative response due to the parameters Aidan has lain out below.

We’ll have slightly negative responses based on the presence of the letter “n” in the sentence and slightly positive responses based on the presence of the letter “y”. Truly neutral responses will only be given if both letters “o” and “k” are found in equal quantities.
We can also have a connotation scale by tallying each letter (ex. p is positive +2, while z is negative -1), and determine a user’s reading level by applying the readability formula to their queries.

public static String maybeAddName(String statement)
This petit method runs a random number generator to decide whether or not to add the user’s name to the end of the string, with randomized punctuation and spacing, of course.

As a parameter, it takes the current response as given by the previous methods. It returns a new version of this response.

private int findKeyword(String statement, String goal, int startPos)

Look at the code below… i stole it straight from magpie… it returns the number where the word starts and -1 if it isn’t in there at all, wow this that might be useful for… i don’t know…. The findHighPriority and findLowPriority methods

    {
        String phrase = statement.trim().toLowerCase();
        goal = goal.toLowerCase();

        // The only change to incorporate the startPos is in
        // the line below
        int psn = phrase.indexOf(goal, startPos);

        // Refinement--make sure the goal isn't part of a
        // word
        while (psn >= 0)
        {
            // Find the string of length 1 before and after
            // the word
            String before = " ", after = " ";
            if (psn > 0)
            {
                before = phrase.substring(psn - 1, psn);
            }
            if (psn + goal.length() < phrase.length())
            {
                after = phrase.substring(
                        psn + goal.length(),
                        psn + goal.length() + 1);
            }

            // If before and after aren't letters, we've
            // found the word
            if (((before.compareTo("a") < 0) || (before
                    .compareTo("z") > 0)) // before is not a
                                            // letter
                    && ((after.compareTo("a") < 0) || (after
                            .compareTo("z") > 0)))
            {
                return psn;
            }

            // The last position didn't work, so let's find
            // the next, if there is one.
            psn = phrase.indexOf(goal, psn + 1);

        }

        return -1;
    }



CONVERSATION CLASS

Well this is a cool class you can use to start a conversation with a bot… the conversation will be centered around one subject and you have to have at least a couple recorded responses to specific things that might be addressed! Conversations can be started by 2 methods, the getNonCommittalResponse and the findHighPriority methods. The conversation class uses arrays, and will get kinda complicated, so be careful. 