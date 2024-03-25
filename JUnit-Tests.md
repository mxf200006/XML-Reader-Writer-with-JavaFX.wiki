1.  ddNewFact class:
   * Adding Null Fact:
      * Attempting to add a null fact.
      * Attempting to save a fact with null type and text.
      * Attempting to save a fact with null text.

   * Adding Empty Fact:
      * Attempting to save an empty fact with empty author, type, and text.
      * Attempting to save a fact with empty type and text.
      * Attempting to save a fact with empty text.

   * Adding Valid Fact:
      * Attempting to save a valid fact with non-null and non-empty author, type, and text.

   * Validation for Fact Addition:
      * Ensuring that adding a null fact results in an "author invalid" status.
      * Ensuring that adding a fact with null type and text results in a "type invalid" status.
      * Ensuring that adding a fact with null text results in a "text invalid" status.
      * Ensuring that adding an empty fact with empty author, type, and text results in an "author invalid" status.
      * Ensuring that adding a fact with empty type and text results in a "type invalid" status.
      * Ensuring that adding a fact with empty text results in a "text invalid" status.
      * Ensuring that adding a valid fact results in a "saved" status.
   * Checking Fact Persistence:
      * Verifying that an added fact is reflected in the XML file after saving.
      * Reading the XML file using a parser to check if the added fact exists.

   * FactListTest class: I have created test cases for for functionality of FactList class. Here is a brief summary of these scenarios.
      * Test that the list size is zero when no facts are added.
      * Test that the list size is one after adding one fact to the list.
      * Test that getting a random fact from an empty list returns null.
      * Test that getting a random fact from a list with one item returns that item.
      * Test that getting a random fact from a list with multiple items returns a valid fact.
      * Test searchAll for Positive Case:
         * Add all test facts to the FactList.
         * For each test fact, search for all instances of its author, text, and type using searchAll.
         * Assert that the result is not null, indicating that all instances of the attributes were found.
      * Test searchAll for Negative Case:
         * Create a test text that does not exist in any of the facts.
         * Add all test facts to the FactList.
         * Search for all instances of the test text in the author, text, and type using searchAll.
         * Assert that the result is null for all searches, indicating that the test text was not found in any attribute of any fact.

   * Test search for Negative Case:
      * Create a test text that does not exist in any of the facts.
      * Add all test facts to the FactList.
      * Create a predicate using the test text and the search method to search for a fact with an author, text, or type matching the test text.
      * Assert that the result is null, indicating that no fact with the test text in any attribute was found.

   * Test search for Positive Case:
      * Add all test facts to the FactList.
      * Choose a random fact from the test facts.
      * Create a predicate using an attribute from the chosen fact and the search method to search for a fact with a matching attribute.
      * Assert that the result is not null, indicating that a fact with the matching attribute was found.