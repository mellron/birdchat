# Meeting Transcript — December 1, 2026, 5:14 PM

**Participants:** Me (Speaker 1), Brandy (Speaker 2), Speaker 3
**Topic:** Getting the epic's Jira stories and PractiTest set up for release submission

> Cleaned-up version of the auto-generated transcript. Spelling, grammar, and obvious transcription errors were fixed, and filler was trimmed. Places where the original audio was unclear are marked *[unclear]*.

---

**Brandy:**
…but the stories specifically — that the Acceptance Criteria and description are as up to date as they need to be.

**Me (00:12):**
Are you just referring to those three stories, or the whole epic?

**Brandy:**
Not just those three.

**Me:**
Okay. I think there are ten, yes. In the entire epic, I think there are ten stories — plus two spikes and three tasks, or something like that. Okay, so for those stories…

**Brandy (00:37):**
We need to make sure all of the subtasks — let me back up. The first step is to make sure the Acceptance Criteria and description match the work that was done in that story. Okay? Then, what Kylie can do is get them all properly pulled into PractiTest.

Then, we need to make sure each story has all the right subtasks:

- Code review
- Unit testing, with evidence — so, some screenshots
- Functional testing, which will be done in PractiTest

Those are the subtasks you need to make sure are created for each of the stories, and then we can help out with some of this.

I'm just trying to figure out where you're at and where I'm at.

**Me:**
Yeah, I would have to go look at them, because we know most of these stories were created before PractiTest existed.

**Brandy:**
Exactly. So that's where we're trying to make sure this is all documented properly. After the Acceptance Criteria and descriptions are updated, all the subtasks are added, the code reviews are done and marked off, and the unit testing is done and marked off — for unit testing, they actually need evidence, like screenshots. That's pretty easy. For functional testing, right now, it doesn't take a ton of people.

This is where Kylie can help us out. You update the Acceptance Criteria and description, then Kylie gets all of the stories properly pulled into PractiTest. Now, in Jira — let me share my screen. Kylie can walk us all through this, and maybe this is something we can plan for tomorrow, because I know it's getting late.

**Me (02:49):**
Okay, so let's find a story.

**Brandy (02:59):**
So, for this story, for example: after we get the Acceptance Criteria and description completely updated, and Kylie gets them all properly pulled into PractiTest, all you're going to do is click **"Generate test with steps"** for each of those stories. It automatically generates, I would say, on average four to ten test cases in PractiTest. It automatically generates the expected and actual results — all of that is automatic.

Now, you can review them at a high level and say, "Yes, this is on par with what I did." But let's say there are ten test cases for each of the ten stories — so there are 100 test cases.

**Me (03:58):**
You can use the pass-all functionality and mark all of the test cases as passed.

**Brandy:**
Right. All the Software Development Life Cycle process is looking for is a PractiTest traceability report. So after you do that, and all of these get marked complete…

**Brandy (04:17):**
…I go into PractiTest and pull the traceability report for this fix version. I changed them all to the same fix version.

**Me (04:29):**
So, in other words, it's the release, right?

**Brandy:**
Yes — this is the release. Here are all the stories that are in it. They each had X number of test cases, and they are all marked passed. Here's the traceability report for it.

**Brandy (04:46):**
Now, in the future, I think we're going to need to have evidence linked to the functional testing subtask in Jira. Right now, they are not requiring that. They just want the traceability report showing that everything is logged in PractiTest and was all marked as passed. So they aren't necessarily looking for evidence for functional testing right now. For unit testing, they still are.

So, as long as the Acceptance Criteria and description are updated, Kylie can get them all prepped. After that's done, we come in, click "Generate test with steps," quickly review them, and mark them all as passed. There's our evidence for PractiTest. If the screenshots are in there for unit testing, all the code reviews are done, and all of the other documentation you'll walk through with Gradient *[unclear — name of person or tool]* is done, then we're all good.

**Me:**
All right.

**Me (05:54):**
So it's just going through all the steps, right?

**Brandy:**
Exactly.

**Me:**
I'm glad, because the change request literally took me three hours to create today. All the moving parts — the research you put out there for the REST API fault work — all of that needed to be included. I just finished it up. It's a tedious process, and I want to make sure it's done right, since it's such a big deal. It's a big deal because people will be riding on the back of this for future APIs, and we may be under some scrutiny. Or maybe that's just me, but I was worried about it.

**Brandy:**
I am too, after last week's superintendent deployment that Kurt was working on.

**Me:**
Yeah, that's my concern too. I want them to look at this change request and not be able to find anything we didn't cover.

**Brandy:**
Exactly. I think the issue on their side was that they submitted it on a Friday morning and were hoping to deploy on Sunday. That wasn't going to happen, so it was a mad-dash rush.

**Brandy (07:23):**
They ended up getting the okay to deploy, even though the ClearPass requirements weren't all met. I wouldn't count on that happening for us.

**Me:**
No. For me, this is all I'm really going to work on.

**Me (07:42):**
I know I have four contractors who want to bug me tomorrow, but I'm going to have to push them off — they bugged me all day today, too. I've got to talk to Fabian about that; he's the lead on this. Are we going to continue to assist the other team's contractors, or is that their job?

**Brandy:**
I see.

**Me:**
I don't want to be that guy, because I really don't want to say there are two separate teams, but that's what it is. No matter how that whole scenario turns out, I can't help them do their job and do mine tomorrow.

**Me (08:23):**
Anyway, I just have to be very polite and let them know they're going to have to wait, because this is my number-one priority. My goal is to get all of this wrapped up by the end of Wednesday — tomorrow — or maybe run into Thursday morning and get it submitted. But it can't go beyond Thursday morning.

**Me (08:45):**
Because it's going to get rejected — guaranteed, something somewhere. I always assume the worst. Then you've got Friday and Monday to keep resubmitting, so you've got two days of going back and forth.

**Brandy (09:03):**
Yep.

**Me:**
So that's my goal.

**Brandy (09:10):**
So I would say: Step one, update those three titles. Step two, go through the description and the Acceptance Criteria. When that review is done, let Kylie and me know so we can get PractiTest ready. In the meantime, we'll get all the subtasks created. If you could start linking any unit testing documentation or evidence you have, we'll just go from there.

**Me (09:42):**
Most of my evidence for the unit testing is the response body returned from Workday — not the email, but the actual data returned back from Workday.

**Brandy:**
I think that's perfectly fine.

**Me:**
Yeah, because that's an actual response with timestamps and everything. The SQL Server Integration Services (SSIS) package in a database doesn't have any screens.

**Brandy:**
Okay.

**Brandy (10:18):**
It's getting pretty late, so I'll let you go. Are you off to City Barbecue?

**Me:**
Nice — I know. Yeah, I'm going to go get some wings. It's wing night.

**Brandy:**
Oh, that sounds good. That sounds great!

**Me (10:43):**
Oh, that'd be great — brisket, pulled pork. Nothing better than that with a cold beer. It's like a dream.

**Speaker 3 (10:55):**
You look so satisfied already. Okay, we'll reconvene tomorrow and work through it. Hopefully we'll be able to get it all submitted, like you said, tomorrow — or at the latest, early Thursday.

**Me:**
Yep. And I have a meeting with Dolly early tomorrow, by the way, but I'm going to get it done.

**Speaker 3:**
Deal. Catch you later.

**All:**
Sounds good. Bye!

---

## Summary of Action Items

**Deadline:** Submit by end of day Wednesday, December 2 — no later than Thursday morning, December 3 (leaves Friday and Monday for resubmissions if rejected).

### Me
1. Update the titles on the three stories.
2. Review and update the description and Acceptance Criteria on every story in the epic so they match the work actually done.
3. Tell Brandy and Kylie when the description and Acceptance Criteria review is finished.
4. Link unit testing evidence (Workday response bodies with timestamps) to each story's unit testing subtask.
5. After Kylie pulls stories into PractiTest: click "Generate test with steps" on each story, review the generated test cases at a high level, and mark them all passed.
6. Talk to Fabian about whether our team should keep assisting the other team's contractors; politely ask the contractors to wait until this is submitted.

### Brandy
1. Create the subtasks on each story (code review, unit testing, functional testing).
2. Pull the PractiTest traceability report for the fix version once all test cases are marked passed.

### Kylie
1. Pull all stories into PractiTest once the description and Acceptance Criteria are updated.
2. Walk the team through the PractiTest process (possibly tomorrow).

### Required for each story before submission
- Description and Acceptance Criteria match the delivered work
- Code review subtask — completed and marked off
- Unit testing subtask — completed, with evidence attached
- Functional testing subtask — test cases in PractiTest, all marked passed
- All stories on the same fix version
- PractiTest traceability report for the release
- Other documentation reviewed with Gradient *[unclear]*
