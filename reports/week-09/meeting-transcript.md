# Week 9 Sprint Review meeting transcript

- **Date:** 2026-11-28
- **Participants:** nataliamotand, Customer

[00:01:16] nataliamotand: Can you hear me?
[00:01:16] Customer: Yeah, hello, I can hear you.
[00:01:16] Customer: How are you?
[00:01:16] nataliamotand: Fine, thanks.
[00:01:16] nataliamotand: How are you?
[00:01:30] Customer: I'm good too, thanks for asking.
[00:01:30] nataliamotand: So I'd like to thank you for your time to be present in this [inaudible].
[00:01:41] nataliamotand: And I also planned a shorter session today because I have to leave by 12.
[00:01:50] nataliamotand: I'm going to Kazan, so I have an appointment with some friends, and that's why the meeting will be a little shorter today.
[00:02:00] nataliamotand: So I just planned for us to go through the usability acceptance tests and a few expectations, alignments about the handoff next week.
[00:02:26] Customer: Okay.
[00:02:26] Customer: Yeah, I can hear you now.
[00:02:26] Customer: Thank you.
[00:02:26] nataliamotand: Did you hear anything that I said, or should I start over?
[00:03:49] Customer: I heard that you said you need to leave by 12.
[00:03:53] Customer: I'm sure it's okay.
[00:03:53] Customer: After that I didn't hear.
[00:03:53] nataliamotand: Okay, I'm going to go [inaudible].
[00:03:53] nataliamotand: I just said that I have an appointment with some of my friends to go to Kazan.
[00:04:07] nataliamotand: That's why I have to leave by 12.
[00:04:13] nataliamotand: And I also planned a shorter meeting, so we'll just go through the usability acceptance tests and a few expectations, alignments about the handoff that we have next week, and we can shortly go through also the implementations that were made in this week.
[00:04:29] nataliamotand: It's not as much as I would like it to be, but we had some alterations in the product, and that's it.
[00:04:45] nataliamotand: So again, thank you for your time, and before we start I'd like to ask you the short questions we usually ask about the recording.
[00:04:53] nataliamotand: So is it okay if I record this meeting?
[00:04:59] Customer: Yes.
[00:04:59] nataliamotand: Is it also okay that we publish a sanitized transcript in our repository?
[00:05:07] Customer: Yes.
[00:05:07] nataliamotand: Okay, thank you.
[00:05:07] nataliamotand: And we can get started.
[00:05:18] nataliamotand: I think the meeting is recording, and if at any time you stop hearing me or for some reason it's disconnected, feel free to send me a message on Telegram to let me know.
[00:05:24] nataliamotand: If I see that I disconnected, I'll also message you so you know that I'm coming back.
[00:05:30] nataliamotand: So that's it, we can get started.
[00:05:38] nataliamotand: This is the sprint review of week nine, and as I mentioned, we are going to do it in this order.
[00:05:46] nataliamotand: So we'll go through the three acceptance tests that you will run on the production build, and then what you expect at the handoff, and at the end I'm going to go through what we did this week.
[00:05:58] nataliamotand: Okay.
[00:05:58] nataliamotand: So about the acceptance tests, you are the user and I'm going to read to you every step of what you're going to do, and we will not click for you and we will not explain the interface either.
[00:06:17] nataliamotand: If for some reason you leave the steps, I will tell you, and we can run the tests again in a fresh library, so the results are about the product by itself and not about some slip that might have happened.
[00:06:31] nataliamotand: And at the end of each test, you tell me if it passes or fails.
[00:06:40] nataliamotand: So firstly, I'd like to ask you if it's okay for you to share your screen.
[00:06:46] Customer: Yeah, I think I can do that.
[00:06:51] nataliamotand: Okay, I shared this link previously on the chat, but I'm going to do it again in case you don't have it handy.
[00:06:59] nataliamotand: So I sent through the ktalk chat the production link.
[00:07:08] nataliamotand: I'd like to ask you to please open a private tab.
[00:07:14] Customer: Uh-huh.
[00:07:14] Customer: In the private tab.
[00:07:14] Customer: Okay.
[00:07:14] Customer: Yes.
[00:07:14] Customer: Okay.
[00:07:25] Customer: Then should I share the screen?
[00:07:29] nataliamotand: You can share it, please.
[00:07:29] nataliamotand: Okay, I can see it.
[00:07:29] nataliamotand: Can you also please open this library that I'm going to send in the chat?
[00:07:45] nataliamotand: I'm also going to share with you in the chat the link to the user acceptance tests that we did, but you don't have to access them, only if you want to read the tasks by yourself, but I'm going to read them to you also, so it should not be a problem.
[00:08:20] nataliamotand: So we can get started with the first user acceptance test.
[00:08:35] nataliamotand: So the first user acceptance test is to make a card from a pasted text, and we can get started with it.
[00:08:44] nataliamotand: So firstly, you should open the Texts tab.
[00:08:44] nataliamotand: All the instructions are there if you want to read.
[00:08:52] nataliamotand: You tell me what you prefer: if you prefer to read it, or should I guide it?
[00:08:56] Customer: Um, I think I should read them by myself.
[00:08:56] nataliamotand: Okay.
[00:08:56] Customer: Make cards from pasted text.
[00:08:56] Customer: Okay.
[00:09:11] Customer: This library is open, opened in a private window, and has a deck, UAT texts.
[00:09:11] Customer: Yeah, I see.
[00:09:22] Customer: Open the Texts tab.
[00:09:22] Customer: Set German as the text language and English as the first language.
[00:09:22] Customer: Paste the text: "Der Apfel ist rot. Die Katze sitzt auf dem Sofa."
[00:09:40] Customer: Click the words Apfel and Katze.
[00:09:40] Customer: Tick the deck UAT texts and click Ask for sentences.
[00:09:40] Customer: The product says that it saved the text and made two cards in one deck.
[00:09:47] Customer: Under Cards of this text, Apfel and Katze each have a German sentence that contains the word and an English translation.
[00:09:56] Customer: Okay, so this test is adequate.
[00:09:56] Customer: Let's proceed with it.
[00:10:10] Customer: So I copied the text.
[00:10:10] Customer: Now we can, okay, maybe the sequence of steps could be a bit different, because I first paste the text [inaudible] the language.
[00:10:34] nataliamotand: Yes, you're right.
[00:10:34] nataliamotand: This test was written beforehand, before we had the alteration, because as you remember, the language choosing was before, but we talked about it and we thought that after might be better, because the user would already have pasted the text, so he would beforehand know the language of the text that he was pasting.
[00:10:53] nataliamotand: But thanks for the notice.
[00:10:53] Customer: Welcome.
[00:10:53] Customer: Click the words Apfel and Katze.
[00:11:05] Customer: Um, okay, like separately, without shift.
[00:11:05] Customer: Tick the deck UAT texts.
[00:11:19] Customer: Okay, and click Ask for sentences.
[00:11:19] Customer: Expected result: the product says that it saved the text.
[00:11:32] nataliamotand: Yeah, it did say that, and made two cards in one deck.
[00:11:37] Customer: Um, oh, no, I didn't, I didn't notice.
[00:11:37] Customer: Did it say that?
[00:11:47] nataliamotand: Yes, there was a warning in the bottom right part of the page.
[00:11:55] Customer: Uh-huh.
[00:11:55] Customer: Okay, so I removed the cards.
[00:11:55] Customer: The text got deleted.
[00:12:03] Customer: I'm trying this scenario again.
[00:12:03] Customer: It's probably not going to create because [inaudible].
[00:12:13] Customer: Oh, yeah, two cards in one deck.
[00:12:13] Customer: Okay.
[00:12:13] Customer: Why wouldn't it create?
[00:12:24] nataliamotand: Technically it shouldn't create because of what we defined.
[00:12:24] nataliamotand: So if the card has the same word and [inaudible] the same context, it should not create two cards.
[00:12:37] nataliamotand: But that enters the meaning records test that we also did, and we'll go through it at the end of the meeting, so we can talk a little more about that at the end.
[00:12:50] Customer: Uh, okay.
[00:12:50] Customer: Before rerunning the test, I deleted the cards, so there were no cards with the same meaning there, therefore it created.
[00:12:56] nataliamotand: Okay.
[00:12:56] nataliamotand: Oh, sorry, I didn't see that you deleted them.
[00:12:56] nataliamotand: Thanks.
[00:13:02] Customer: Oh, no problem.
[00:13:02] Customer: Okay.
[00:13:02] Customer: Under, um, yeah, I do see Cards of this text.
[00:13:10] Customer: Apfel and Katze are here.
[00:13:10] Customer: Each has a German sentence that contains the word, and an English translation.
[00:13:20] Customer: Right.
[00:13:28] Customer: Okay, "I'm eating a red apple."
[00:13:28] Customer: Okay, that's right.
[00:13:28] Customer: Yeah, this is the process.
[00:13:28] nataliamotand: Okay, great.
[00:13:28] nataliamotand: Shall we proceed to the next one?
[00:13:44] Customer: Yes.
[00:13:44] nataliamotand: So just to make sure we have it on record, do you accept the user acceptance test?
[00:13:53] nataliamotand: Pass, fail, or you cannot tell?
[00:13:53] Customer: Uh, it passed.
[00:13:53] nataliamotand: Thank you.
[00:14:01] nataliamotand: We can move forward with the second one.
[00:14:01] nataliamotand: Great.
[00:14:13] Customer: Okay, the next test, UAT-02: study the cards of the day and study ahead.
[00:14:13] Customer: Start state: the test library is open in the private window, and its deck UAT study has cards due today and the card due later.
[00:14:36] Customer: Uh, okay.
[00:14:36] Customer: UAT study.
[00:14:36] Customer: Open the Study tab.
[00:14:36] Customer: Select only the deck UAT study and click Start session.
[00:14:44] Customer: Show the answer of each card.
[00:14:44] Customer: Answer Again to the first card, and Good to every card that follows until the session ends.
[00:14:55] Customer: In the Reorder box, leave the number next to Study ahead at one and click Add to today.
[00:15:13] Customer: Okay.
[00:15:13] Customer: Expected result: each answer button shows when the card comes back, and the card answered Again comes back before the session ends.
[00:15:27] Customer: What do you mean, each answer button shows when the card comes back?
[00:15:27] Customer: I will see that.
[00:15:40] nataliamotand: Um, yes, you do remember the button Show translation, that some of the users didn't quite understand it.
[00:15:47] nataliamotand: We changed the name of the button [inaudible] instead of Show translation, [inaudible].
[00:16:02] Customer: Got it.
[00:16:02] Customer: Ah, okay.
[00:16:15] Customer: Each answer button, I mean, this button at the bottom will show when the card comes back.
[00:16:15] Customer: Okay.
[00:16:22] Customer: After Add to today, the later card with the nearest date is listed at the end of Due today, and the product says Order saved.
[00:16:36] Customer: Okay.
[00:16:36] Customer: So this will be inside the session.
[00:16:40] nataliamotand: Um, yeah.
[00:16:40] Customer: And this will be inside the Study tab, I assume.
[00:16:40] nataliamotand: Yes.
[00:16:53] Customer: Okay.
[00:16:53] nataliamotand: After you leave the study session, you'll be able to change a card from later to study today.
[00:16:53] Customer: Okay.
[00:17:02] Customer: In the Study tab, I select only this deck, UAT study.
[00:17:08] nataliamotand: Mm-hmm.
[00:17:08] Customer: And the UAT study has cards due today and a card due later.
[00:17:19] Customer: Okay.
[00:17:19] Customer: I see two cards due later.
[00:17:19] Customer: I guess I will normalize this.
[00:17:27] nataliamotand: Thank you.
[00:17:27] Customer: Okay.
[00:17:27] Customer: Card due later.
[00:17:27] Customer: Open the Study tab.
[00:17:27] Customer: I select only this.
[00:17:35] Customer: Okay.
[00:17:35] Customer: Click Start session.
[00:17:35] Customer: Okay.
[00:17:35] Customer: Show the answer of each card.
[00:17:43] Customer: Answer Again to the first card.
[00:17:47] Customer: Show answer.
[00:17:47] Customer: Answer Again to the first card.
[00:17:47] Customer: It was Milch.
[00:17:47] Customer: Answer Again.
[00:17:55] Customer: And Good to every card that follows.
[00:17:55] Customer: Good.
[00:17:55] Customer: Good.
[00:17:55] nataliamotand: You can see in the [inaudible] that there's a mark for when the cards should come again.
[00:18:06] nataliamotand: Right.
[00:18:13] Customer: Um, I now see the word for which I answered Again until the session ends.
[00:18:13] Customer: So this holds.
[00:18:27] Customer: Uh, okay.
[00:18:27] Customer: And I also see when it will appear again, like in four days and six days.
[00:18:37] Customer: Okay, I'll answer Good.
[00:18:37] Customer: And then go back to the decks, I guess, in the Reorder box.
[00:18:48] Customer: So I returned to the Study tab.
[00:18:48] Customer: In the Reorder box, leave the number next to Study ahead at one and click Add to today.
[00:18:55] Customer: Uh, okay.
[00:19:05] Customer: Expected result: each answer button shows when the card comes back.
[00:19:10] Customer: Oh, yeah, this was due during the session.
[00:19:10] Customer: And the card answered Again comes back before the session ends.
[00:19:17] Customer: Yeah, Milch came back before the session ended.
[00:19:24] Customer: After Add to today, the later card with the nearest date is listed at the end of Due today.
[00:19:33] Customer: That's right.
[00:19:33] Customer: And the product says Order saved.
[00:19:33] Customer: Can I...
[00:19:42] nataliamotand: Yes, of course.
[00:19:42] Customer: Okay.
[00:19:42] Customer: I can move it to later.
[00:19:42] Customer: I guess I can't move it to later.
[00:19:51] Customer: Oh, I know, I can.
[00:19:51] Customer: Okay.
[00:19:51] Customer: And I see, if I Add to today, Order saved.
[00:19:51] Customer: Yeah, I do see this.
[00:20:02] Customer: Um, great.
[00:20:02] Customer: Can I select several cards and add to the day?
[00:20:02] Customer: Ah, so it's for one card.
[00:20:13] Customer: Okay, it's outside of this user acceptance test.
[00:20:13] Customer: I will check it later.
[00:20:20] Customer: Okay, I see that this test also passes.
[00:20:29] nataliamotand: So, thanks.
[00:20:29] nataliamotand: This was something that we added from the previous week to this one, and we can discuss it at the end of this meeting.
[00:20:43] nataliamotand: But the way it works right now, we can also explain it, but you can see it at the top when you select it as due today.
[00:20:51] nataliamotand: That was the change that we made, but the other things still can be done, like the check and drag also.
[00:21:05] nataliamotand: So that's it.
[00:21:05] nataliamotand: We can go through the rules it follows at the end of the meeting.
[00:21:09] nataliamotand: But for now, you can ask if you want, or you can go ahead with the user acceptance test.
[00:21:23] Customer: I prefer to follow your plan.
[00:21:23] Customer: So let's go.
[00:21:29] nataliamotand: Let's proceed to the user acceptance test number three.
[00:21:33] Customer: Okay.
[00:21:33] nataliamotand: Thank you.
[00:21:33] Customer: Okay.
[00:21:33] Customer: This test: find cards and organize them [inaudible].
[00:21:46] Customer: The test library is open, with the cards Haus and Garten and the deck UAT target.
[00:21:53] Customer: Uh, okay.
[00:21:53] Customer: So there is a deck UAT target, that has the words, I guess, UAT target.
[00:22:06] Customer: The deck has no cards yet.
[00:22:20] nataliamotand: No, like, the cards Haus and Garten exist and the deck UAT target exists also, in this type of state.
[00:22:29] nataliamotand: But in the beginning, the cards aren't supposed to be inside the deck.
[00:22:35] nataliamotand: You are going to put them in there.
[00:22:40] Customer: Uh-huh.
[00:22:40] Customer: Um, okay.
[00:22:40] Customer: So the card exists separately from it.
[00:22:40] Customer: I will read further.
[00:22:40] Customer: Okay.
[00:22:53] Customer: Open Your cards.
[00:22:53] Customer: Type Haus in Search your cards and clear the search.
[00:23:06] Customer: Okay, I clear the search.
[00:23:06] Customer: Um, [inaudible] Haus and Garten.
[00:23:06] Customer: Okay.
[00:23:06] Customer: [inaudible] Haus.
[00:23:23] Customer: Okay.
[00:23:23] Customer: Tick Haus and Garten and use the Decks button to add them to the deck UAT target.
[00:23:36] Customer: Tick only Garten and click Hide.
[00:23:36] Customer: Then open the Study tab and select only the deck UAT target.
[00:23:48] Customer: Okay.
[00:23:48] Customer: Um, the search lists only Haus, and the deck UAT target shows two cards in the filters of Your cards.
[00:24:01] nataliamotand: Mm-hmm.
[00:24:01] Customer: The Study tab offers only Haus because Garten is hidden.
[00:24:08] Customer: Okay, I'm here to add them to the deck UAT target.
[00:24:08] Customer: Use the Decks button to add them to the UAT target.
[00:24:19] Customer: Okay.
[00:24:19] Customer: Now I say: tick only Garten and click Hide.
[00:24:30] Customer: Okay, hidden.
[00:24:30] Customer: Then open the Study tab and select only the deck UAT target.
[00:24:39] Customer: Um, the search lists only Haus, and the deck UAT target, uh, so the search here listed, oh sorry, here listed only Haus.
[00:24:52] Customer: Yes.
[00:24:52] Customer: And the deck UAT target shows two cards in the filters of Your cards.
[00:25:06] Customer: Deck UAT target, after clearing the search again, two cards in the filters of Your cards.
[00:25:18] Customer: Uh, okay.
[00:25:18] Customer: The Study tab offers only Haus because Garten is hidden.
[00:25:25] Customer: Uh, okay.
[00:25:25] Customer: I can see that.
[00:25:25] Customer: Yeah, I think the wording could be improved.
[00:25:34] Customer: And the test could be more cohesive, or [inaudible], more clear, I don't know what to call this.
[00:25:45] Customer: I mean, you test two things in one test, like the search of Haus and adding to a deck, but those actions are not connected in any way.
[00:26:05] Customer: You could have said: use the search to find the Haus, tick it, then use the search to find the Garten and tick it, then clear the search.
[00:26:22] Customer: Then you got two cards found.
[00:26:22] Customer: You can use the Decks button to add them to the deck.
[00:26:37] Customer: So this will be a continuous flow.
[00:26:37] Customer: And you'll exercise clear as well, because I need to type in another word.
[00:26:48] Customer: But at least they will be connected.
[00:26:52] Customer: Uh, okay.
[00:26:52] Customer: And the expected result.
[00:26:52] Customer: Yeah, I can confirm that I saw what was expected.
[00:27:06] Customer: Yeah, so I think this test also passes.
[00:27:10] nataliamotand: Okay, thank you.
[00:27:10] nataliamotand: Thank you for the observation.
[00:27:10] nataliamotand: It was really good for the flow, I agree with you.
[00:27:17] nataliamotand: It would have been easier for the user to fulfill the test, and you would be able to see how the search bar works aligned with your current selection.
[00:27:31] nataliamotand: So that was it.
[00:27:31] nataliamotand: And user acceptance test number three, is it accepted, pass or fail?
[00:27:47] Customer: Uh, yeah, it's a pass.
[00:27:51] nataliamotand: Thank you.
[00:27:51] nataliamotand: So I guess now, thank you for testing the product and following the steps in the user acceptance tests.
[00:28:00] nataliamotand: So we can talk a little more now about the handoff.
[00:28:08] nataliamotand: If you want, you can stop sharing your screen.
[00:28:15] Customer: Mm-hmm.
[00:28:16] nataliamotand: So, about the handoff, we were, we wanted to, tell us by the end of the course, when the product goes to you, what do you expect to receive and what should the product be ready for?
[00:28:45] Customer: Uh-huh.
[00:28:45] Customer: Okay.
[00:28:45] Customer: I expect to receive the repository.
[00:28:50] Customer: I mean, it should stay available to me till the end of the course.
[00:29:01] Customer: And also the deployment instructions that are verified to be working on a freshly created VM.
[00:29:14] Customer: And the README, edited to target people coming from outside of the project, not to me.
[00:29:41] Customer: It shouldn't be focused on the customer or the course instructors.
[00:29:41] Customer: It should rather be focused on general users.
[00:29:47] Customer: So how can they use your product?
[00:29:47] Customer: How can they deploy it and so on?
[00:29:55] Customer: So maybe you can look at other projects, look for inspiration, how they write their README, and try it in some similar way.
[00:30:07] nataliamotand: Okay, thank you.
[00:30:07] nataliamotand: About the deployment instructions that you mentioned, should we give them to you in a separate document, like a PDF, or should it be in the repository?
[00:30:20] Customer: They should be in the repository.
[00:30:23] nataliamotand: Okay.
[00:30:23] nataliamotand: Also another question: in your opinion, what do you think is missing from what we have today?
[00:30:37] Customer: Um, well, I [inaudible].
[00:30:37] Customer: Where was it?
[00:30:37] Customer: Can I add to later?
[00:30:53] Customer: Oh, yeah.
[00:30:53] Customer: So here, I think this thing should probably be somewhere here.
[00:31:00] Customer: So this is a total limit for today.
[00:31:15] nataliamotand: And I don't see your screen.
[00:31:15] Customer: Oh, sorry.
[00:31:15] Customer: Yeah.
[00:31:15] Customer: Sure.
[00:31:20] Customer: Okay, so I moved the card from due today to later.
[00:31:34] Customer: And they see Study ahead.
[00:31:34] Customer: Okay, I see, I will study two cards.
[00:31:34] Customer: I can count them, but if there are a hundred cards, I won't count them.
[00:31:42] Customer: And if I want to study 120 cards exactly, I would prefer not to count them manually.
[00:32:01] Customer: So what I would prefer is to have this daily limit, probably here, that would show how many cards I'm going to study.
[00:32:11] Customer: And entering a number should select this number of cards in total, so that I can drag them here and have the set of cards that I study today.
[00:32:37] nataliamotand: Okay.
[00:32:37] nataliamotand: So I have a few questions about that.
[00:32:37] nataliamotand: First of all, the text would change from Study ahead to Study today, so the user understands it, right?
[00:32:52] nataliamotand: But since we're moving it to the top, if the user puts a number that's less than the number of due today, what should happen?
[00:33:00] nataliamotand: Some of the cards that are due today should be moved to due later, like tomorrow maybe, or we should just keep it the way it is and only implement what he puts there, and Study today as an add for later.
[00:33:21] Customer: Um, that's a good question.
[00:33:21] Customer: Probably we should not call it Study ahead, Study today.
[00:33:36] Customer: Or we can call it, let me think a bit.
[00:33:36] Customer: So yeah, there are two ways.
[00:33:50] Customer: Either we simply select this number of cards, make this button just about the selection.
[00:34:01] Customer: The user types the number, like two, and two of the first cards are selected.
[00:34:10] Customer: Then the user can do whatever they want with them.
[00:34:10] Customer: They can move them to later or to due today, together.
[00:34:16] Customer: And another option is that we automate something.
[00:34:26] Customer: As you mentioned, for example, right now two cards are due today, and the user types the number one here.
[00:34:35] Customer: And then this card may stay in due today and all other cards should move to later.
[00:34:42] Customer: This is also an option.
[00:34:42] Customer: Or if they type a number that is more than the number of cards due today, then cards from later are added.
[00:34:52] Customer: I don't know which way is better, but anyway, I think the affected cards should get a selection.
[00:35:04] Customer: Whenever the user types the number, I don't know which way would be less surprising for the user.
[00:35:26] Customer: Yeah.
[00:35:26] Customer: So it would be better to try with real users.
[00:35:26] Customer: However, there is no time for that in the course, unfortunately.
[00:35:33] nataliamotand: So this should remain an open question.
[00:35:38] nataliamotand: Um, okay.
[00:35:38] nataliamotand: We can implement either way and align with you by chat, since we won't be able to, actually, this is the last sprint review, right?
[00:36:00] Customer: You'll have the Sprint 10 review, the handoff itself.
[00:36:07] nataliamotand: Ah, okay.
[00:36:07] nataliamotand: It's going to be a meeting also, right?
[00:36:10] Customer: Yeah, yeah.
[00:36:10] Customer: And you will show the released version of the product.
[00:36:17] nataliamotand: Ah, but since it's going to be the handoff, we won't be able to alter something.
[00:36:21] nataliamotand: So I guess the best option is for us to implement it and let you know that we decided to make it this way and the reasons, and then you can see if you agree and if it's the best for the user.
[00:36:38] Customer: Yeah, if you prefer to implement it, yeah, go on.
[00:36:38] Customer: If not, it's also okay, but just record the comment.
[00:36:47] Customer: Okay.
[00:36:47] Customer: Other comments.
[00:36:47] Customer: So still, I think this button would be more discoverable somewhere here.
[00:37:03] Customer: But I mentioned this in the previous meeting.
[00:37:10] Customer: And the English word is missing here.
[00:37:10] Customer: So I don't know what Apfel is, and I can't easily infer this from the context.
[00:37:26] Customer: Maybe, like, [inaudible].
[00:37:34] nataliamotand: I have a suggestion: maybe highlight the words, both in the sentence and the translation.
[00:37:39] nataliamotand: So we don't have to add it in a column, but it's still visible to the user which word in the translation it refers to.
[00:37:46] nataliamotand: So in this case, in the sentence we would highlight Apfel, and in the translation we would also highlight Apple.
[00:37:52] Customer: Yeah.
[00:37:52] Customer: This might work.
[00:38:01] Customer: However, you will then need to handle some idioms.
[00:38:01] Customer: Like, what if it's not a noun, but an idiom? [inaudible].
[00:38:15] Customer: The translation of an idiom in English can be a non-consecutive span of words.
[00:38:23] Customer: So maybe one word here, another one here.
[00:38:33] Customer: So you will probably need to prompt the LLM to add some marks to highlight the idiom, the translated idiom.
[00:38:42] Customer: So this might introduce some complications.
[00:38:42] Customer: It's doable, but it's extra work.
[00:38:55] Customer: So maybe just some translation of the word to English would suffice.
[00:39:06] nataliamotand: Okay.
[00:39:06] Customer: Yeah, I like your idea, but it's extra work.
[00:39:15] Customer: And you're finishing the course.
[00:39:21] Customer: So anyway, this project stays, maybe I work on it later, or maybe someone else, or maybe you.
[00:39:29] Customer: And it's important to document the ideas, but there is no need to implement them right now.
[00:39:37] nataliamotand: Okay.
[00:39:37] nataliamotand: So also here on the screen, we changed the way that you mentioned.
[00:39:46] nataliamotand: So your text is not on the same page anymore, and you can see it in a different kind of sub tab.
[00:39:46] Customer: Oh, nice.
[00:39:52] nataliamotand: And, yeah, you can easily find it without scrolling.
[00:39:52] Customer: How does it...
[00:40:04] Customer: Oh, mobile, it also looks good as well.
[00:40:04] Customer: Oh, nice, buttons at the bottom on mobile.
[00:40:18] Customer: Nice.
[00:40:18] Customer: Archived, Active.
[00:40:18] Customer: The editor works.
[00:40:18] Customer: Nice.
[00:40:18] Customer: Okay, Archive text, Delete text, Cards.
[00:40:35] Customer: Yeah, the translation to English would help here as well.
[00:40:35] Customer: But other things are in place.
[00:40:49] Customer: And I can do some actions with them.
[00:40:49] Customer: Great.
[00:40:49] Customer: Okay.
[00:40:49] Customer: There's a bit of scrolling issues, but it's doable.
[00:41:02] Customer: Okay, for example, there is no deck for this language.
[00:41:02] Customer: Okay.
[00:41:02] Customer: Great.
[00:41:02] Customer: So, but I think the review of what you changed was the short part of your plan.
[00:41:29] Customer: Was it?
[00:41:29] nataliamotand: Yes.
[00:41:29] Customer: Okay.
[00:41:39] Customer: So what was the second one?
[00:41:39] Customer: Could you please remind?
[00:41:39] nataliamotand: Oh, but we handled it.
[00:41:39] nataliamotand: Yes.
[00:41:51] nataliamotand: But the question that you are answering right now is: what is missing from the product that we should have today?
[00:41:51] Customer: Okay.
[00:41:56] Customer: Um, like, nothing too critical.
[00:41:56] Customer: You have decks, you have texts.
[00:42:11] Customer: The generation does work, the reordering works.
[00:42:11] Customer: Maybe authentication would be nice, like instead of "my library".
[00:42:22] Customer: And a completely offline mobile version mode would be very nice.
[00:42:33] nataliamotand: So the two things are the login and the mobile version?
[00:42:39] Customer: Yes.
[00:42:39] Customer: And the audio as well.
[00:42:39] Customer: Yeah, but otherwise the MVP is pretty much complete.
[00:42:50] nataliamotand: Mm-hmm.
[00:42:50] nataliamotand: Thank you.
[00:42:50] nataliamotand: I have a question about the login.
[00:42:50] nataliamotand: I was wondering if maybe the login should be obligatory, or should it only be optional for the user, to save their progress and cards and decks, not only related to the library but related to the login by itself?
[00:43:12] nataliamotand: So when you open the product, should it give a login page where you have to do the registration, or should it be just an action for the user?
[00:43:28] Customer: Um, I don't quite remember what happens in Anki, when they ask for a login.
[00:43:41] Customer: Let me check quickly.
[00:43:43] nataliamotand: If I'm not mistaken, but you can check, you can use Anki without a login.
[00:43:49] nataliamotand: The login is only optional, if I'm not mistaken.
[00:43:53] Customer: Yeah.
[00:43:53] Customer: Um, you can import, not an import.
[00:43:53] Customer: So there is a button to synchronize the collection with an account on AnkiWeb.
[00:44:08] Customer: And there are some decks.
[00:44:26] Customer: And you can pull them into your collection, into your application.
[00:44:36] Customer: Otherwise, yeah, Anki can be used without synchronizing with the account.
[00:44:48] Customer: So I think a forced login when opening the application is not necessary.
[00:45:00] Customer: Some button to connect to the site would be all right.
[00:45:11] Customer: Um, do I think that really, okay, let me think a bit.
[00:45:11] Customer: So I mentioned that in Anki, there is a drawback that if you edit something in your collection, then you need to push these changes to the server, after you synchronized your local deck with the remote.
[00:45:41] Customer: Yeah, symmetrically, if you edit something in the shared deck, [inaudible], if you synchronize that deck with another device and you edit it on that device and push the changes to AnkiWeb, then you need to pull these changes from your phone.
[00:46:18] Customer: From AnkiWeb, and the application has to reconcile the changes, either use the upstream changes from AnkiWeb or your local changes.
[00:46:36] Customer: So you can get some conflicts.
[00:46:36] Customer: So as a solution, I suggested that you can edit your deck, change your word or sentence on the device, but the application must be connected to the server.
[00:46:55] Customer: So when it's not connected, you cannot edit the deck.
[00:46:55] Customer: So I'm not sure about the login, if it is an optional feature.
[00:47:15] Customer: In this paradigm, when you can edit only when connected to the server, you cannot really create a deck, because you cannot edit it.
[00:47:29] Customer: You cannot even add some cards to it, because you're offline.
[00:47:38] Customer: So in this case, login may be essential, and not some optional feature, but maybe it's important to force the users to login when they open the application.
[00:47:57] Customer: Okay, that's the first part.
[00:47:57] Customer: And the second part is: you should signal to the user when they are not connected to the server, either make the decks inactive or show some warning.
[00:48:15] Customer: But anyway, the user should see that they cannot edit things.
[00:48:22] Customer: They cannot even review their cards, because it changes their information.
[00:48:30] Customer: Yeah, sorry for this long [inaudible].
[00:48:34] nataliamotand: Oh, no, no problem at all.
[00:48:39] nataliamotand: It's good for us to understand.
[00:48:39] nataliamotand: I'm not sure we'll be able to implement that.
[00:48:43] nataliamotand: We'll surely try, but if not, it's good for the documentation on future improvements.
[00:48:49] nataliamotand: And then if we can [inaudible] how exactly it should work, it's good for documentation.
[00:48:55] nataliamotand: So don't worry.
[00:48:55] nataliamotand: We still have time.
[00:49:03] Customer: Yeah, not so much.
[00:49:03] Customer: So what do you plan to discuss next?
[00:49:08] nataliamotand: Right now it's just going quickly through what we changed from last week.
[00:49:14] nataliamotand: So, you know, we had some alterations, some of them you can see.
[00:49:18] nataliamotand: And so it's just going quickly through them, so you see what was changed.
[00:49:26] Customer: Okay.
[00:49:26] Customer: Do you like to demonstrate yourself, or [inaudible]?
[00:49:32] nataliamotand: I can tell you, and you can see it for yourself also.
[00:49:32] nataliamotand: It's no problem.
[00:49:37] nataliamotand: And some of the things that I'm going to say, it was something that you saw in the user acceptance tests.
[00:49:43] nataliamotand: So the first one was that in the Texts tab, after you ask for sentences, the text field is cleared out.
[00:49:55] nataliamotand: In the beginning, when you put there and you asked, the text was [inaudible], I don't know if you remember, but you had to click again.
[00:50:07] nataliamotand: And this was something that we implemented because the users complained about it during the usability test, they expect the text to be cleared out, so they could put other texts without pressing Ctrl+A.
[00:50:23] nataliamotand: So this was a detail that we changed.
[00:50:30] nataliamotand: And we also added this short instruction about the text languages.
[00:50:36] nataliamotand: It's right there before "Click the words you don't know".
[00:50:40] nataliamotand: Oh, after, sorry, after the text language, or the text you paste.
[00:50:54] nataliamotand: I don't know if the best is to leave the instructions like this, or maybe do something that we also discussed, about the little hover with the eye kind of sign, so the user knows that there's information.
[00:51:13] Customer: I think it's okay.
[00:51:13] Customer: Each new card has a sentence.
[00:51:23] Customer: Okay.
[00:51:23] Customer: Yeah, this is a bit long, but I think it explains what happens.
[00:51:32] Customer: As for Ask for sentences, I think the mechanic is not optimal, because maybe I click two words, ask for sentences, then I decided to add one more word.
[00:51:50] Customer: Where can I find the text?
[00:51:52] Customer: If I know where to find it, then yes, but if I did not notice "Your text", then some trouble.
[00:52:10] Customer: So maybe adding some button to clear the text explicitly, or not clear, maybe it can say something like "Moved to your texts", so that it's more obvious where to search for the text.
[00:52:33] nataliamotand: Uh, okay.
[00:52:33] nataliamotand: Makes sense.
[00:52:35] Customer: Yeah.
[00:52:35] Customer: It would be better.
[00:52:35] Customer: Okay.
[00:52:39] Customer: Then what else did you change?
[00:52:41] nataliamotand: Also, do you remember the filters with the [inaudible] the full language?
[00:52:49] nataliamotand: I don't think it's there.
[00:52:49] nataliamotand: I think it's [inaudible], but we also changed that.
[00:52:56] nataliamotand: Right now it doesn't show DE to EN anymore, but it shows the full language.
[00:53:04] nataliamotand: Also in the Study tab, before, in the decks, it was like [inaudible].
[00:53:14] Customer: So there are filters.
[00:53:14] Customer: Yeah, now there are no filters.
[00:53:23] nataliamotand: Yes, but it's because there exist no other decks.
[00:53:23] nataliamotand: But if you create another deck, you can create another deck, and maybe Russian, show German, and you can put a random title.
[00:53:36] nataliamotand: I think the filter will appear, with the full language.
[00:53:36] Customer: Great.
[00:53:46] nataliamotand: Yes.
[00:53:46] nataliamotand: So also the layer in your Cards tab, do you remember the layer with the decks?
[00:53:46] nataliamotand: We changed that, so it doesn't exist anymore.
[00:53:52] nataliamotand: Now it shows when the card is hidden or not.
[00:53:52] nataliamotand: And also if you see in the mobile version, the sentence shows in full now, and the text was moved to after deck, like we agreed on.
[00:54:10] Customer: The text was moved.
[00:54:10] Customer: Um, yeah, I see that.
[00:54:10] Customer: I'm still missing the English word and the English translation here.
[00:54:21] nataliamotand: Oh, yes.
[00:54:21] nataliamotand: We only [inaudible] the English word.
[00:54:27] nataliamotand: We don't have that yet, but the English translation is at the bottom.
[00:54:35] nataliamotand: When you click the sentence, you can see, after Text, the translation.
[00:54:35] Customer: Okay.
[00:54:51] nataliamotand: You can go ahead.
[00:54:51] Customer: Sorry.
[00:54:51] Customer: Um, oh, I wanted to comment that a translation is usually more important than which deck the word and the card belongs to.
[00:55:09] Customer: But since it will probably be visible on the card, this comment will be addressed.
[00:55:16] Customer: So uncollapsing the card will just show the deck and text.
[00:55:16] Customer: The sentence will already be visible.
[00:55:27] nataliamotand: Um, okay, let's go ahead.
[00:55:27] nataliamotand: Also, if you click any checkbox and open the card, yes, I don't know why it's not showing, but do you know the thing that we did for the decks, to move the cards to the decks?
[00:55:44] nataliamotand: Now it also has icons.
[00:55:44] nataliamotand: I don't know if you remember it.
[00:55:51] nataliamotand: I don't understand why it's not appearing.
[00:56:00] Customer: I see something at the bottom that has [inaudible].
[00:56:00] Customer: I'm not seeing it.
[00:56:00] Customer: Maybe it's because of the screen sharing.
[00:56:09] nataliamotand: But anyway, we also added the icons.
[00:56:09] nataliamotand: So the icons now exist in the card.
[00:56:09] Customer: Ah, okay, I'm seeing now.
[00:56:22] nataliamotand: So, if you open a card, beforehand, you uncollapse it, there are the icons there, and the icons didn't exist in the other box, but now they do.
[00:56:39] nataliamotand: Most of the implementations that we did are details, but just to go through them.
[00:56:47] nataliamotand: And also, I guess, for the alterations in the product, that's it.
[00:56:57] nataliamotand: But we also did the meaning records tests that, a few weeks back, you told us to make some alterations in the prompt we sent to the model.
[00:57:03] nataliamotand: And we did that, I did that yesterday, and the change was not very significant, but there was improvement.
[00:57:17] nataliamotand: So I'm going to send you the link in the chat for the PR that we opened about that, and we're going to go ahead with the improvement.
[00:57:22] nataliamotand: So that was it for the meeting today.
[00:57:29] nataliamotand: Ah, now you can see, in the deck, we also have the language.
[00:57:40] Customer: Oh, [inaudible] here.
[00:57:40] Customer: Nice.
[00:57:40] nataliamotand: So that was it for today.
[00:57:40] nataliamotand: Do you have any other considerations?
[00:57:52] Customer: No, I think I don't have other comments for this meeting.
[00:57:52] Customer: Thanks a lot for implementing the improvements.
[00:58:00] Customer: And finishing this project timely, and mostly completely.
[00:58:13] Customer: This is a nice MVP.
[00:58:13] nataliamotand: Thank you.
[00:58:13] nataliamotand: So it was really nice that we're going to have another meeting for the [inaudible] advice and our overall impression of the course.
[00:58:22] nataliamotand: But it was really nice for me to take this course.
[00:58:27] nataliamotand: I really like implementing the project, and the dynamic of the sprint reviews is a little different for me, because I didn't have them in a kind of university environment.
[00:58:42] nataliamotand: So it was really different, and I really liked conducting these meetings and talking to you about the improvements of the product.
[00:58:47] nataliamotand: But we'll have more chance to talk about this later.
[00:58:53] nataliamotand: Right now, I'd like to thank you for having the time for this meeting.
[00:58:58] nataliamotand: And I'd like to wish you a great weekend.
[00:59:03] Customer: Thanks a lot.
[00:59:03] Customer: I wish you a great weekend as well.
[00:59:03] Customer: Enjoy it.
[00:59:03] Customer: Goodbye.
[00:59:09] nataliamotand: Thanks.
[00:59:09] nataliamotand: Bye-bye.
