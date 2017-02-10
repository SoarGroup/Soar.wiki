_**In an effort to make the issues list focused on things that can get immediate attention and don't require re-design or major refactoring, I've moved some of the issues that we've classified as architectural suggestions or feature-requests here.   **_

***
Jon Voight: Many kernel data structures are still in 32 bits that could be 64 bits, such as the hash tables. These things need to be moved to 64 bits.

***
Bob Marinier 2008-06-13: Some of the constants contained in sml::sml_Names (sml_Names.h in ConnectionSML) are redundant with constants contained in soar_TraceNames (soar_TraceNames.h in shared). These should be removed from sml_Names in order for it to be clear which constants are used by the kernel vs. the ones used exclusively by SML.

***

Bob Marinier 2007-05-26: Currently, running Soar is a blocking call. Given the way we (at UM at least) typically design environments, Doug says it makes more sense for run to be non-blocking. Dave Ray points out, however, that in some cases blocking is better, and in the typical SoarTech case, running is asynchronous, so it doesn't matter much.

This kind of change would break existing code, so the possibilities include waiting until Soar9 (in which lots of stuff will break anyway), or to leave existing stuff the way it is and just introduce new methods that are non-blocking (so people have a choice). If it makes sense, the flexible route is probably best. I don't know if this interacts with the threading model stuff (bug 1001) at all.

From Douglas Pearson on May 27, 2007 01:52:34

I think if we allowed run to be non-blocking only in the case where there's a separate thread already running in the kernel it shouldn't be too hard to do.

Basically, if you're hard core (or use Tcl) you control the threads and deal with the blocking problems. If you want an easy life (but a bit slower) you let us take over the threading.

Which suggests making it an optional mode would be the way to go.

From Dave Ray on May 27, 2007 07:15:34

I think if you add some threading helper support as discussed in bug 1001, then this bug basically goes away. That is, leave run as a blocking call and providing non-blocking run support through the threading helper. I don't think there's any need to add any special modes to the run command or anything. Some considerations driving these conclusions:

To make run non-blocking, you have to have a dedicated thread which is a non-starter for Tcl-based systems. Having run block is really nice for building unit tests and batch runs where you want to create an agent, run it a few steps, and then do something else. We've done this quite a bit at SoarTech. That said, this may be a separate bug report, but it would be nice if the run control could tell give more details about which agents are currently running and provide the ability to add an agent to the set of running agents. It seems like it's pretty easy to naively cause a reentrant run call within a callback which the run control code doesn't seem to handle that well. A situation like
this:

run agent A
update event
run agent B
... weird things happen ...

***

Bob Marinier 2007-10-28: add exec-like RHS function that automatically puts spaces between args

When calling RHS functions, generally you would use either "cmd" (for calling Soar commands) or exec (for calling custom RHS functions). "cmd" automatically puts spaces between the arguments, but exec does not (because people might want to concatenate the args).

Dave Ray makes two points about exec: concatenating arguments is definitely the less common case, and there is already a concat RHS function that does this explicitly. I didn't even know there was a concat function (it's not documented; looking at the code, it appears to have been added by gSKI).

Changing exec now would be bad for compatibility reasons, so Dave and I agree that the best option is to introduce a new exec-like function that automatically puts the spaces between the args (this should result in cleaner Soar code, too). Dave suggests that, "in the great Unix tradition", this function be called execv.

From Dave Ray on October 28, 2007 14:00:27

That's funny. I didn't even know that concat was a gSKI thing. In any case, it's definitely useful.

I was partly joking by suggesting execv, but I can't really think of anything better that's still compact enough to not be annoying to type.

Also, I don't think that just putting spaces between the arguments will be sufficient for the general case. If any of the arguments have spaces in them, you've got problems. I'd suggest one of two approaches:

Expand the RHS function interface to allow for multiple arguments rather than the single pArgument we have now. They could come in as a vector of strings. This is what the original gSKI RHS function API did.

If the first approach requires too much fussing with the API, define a standard way to format the arguments, with escapes as necessary and provide an API function that knows how to parse them. Something like:

pArgument = "Argument with spaces", 33, "Argument with "quotes""

And then an API function something like this:

vector args = sml::ParseRhsArguments(pArgument) @ghost
     
From Douglas Pearson on October 28, 2007 22:50:05

That's a good point about handling arguments with embedded spaces. Another option rather than defining our own escape/parameter API would be to encode the arguments as XML and then pass the string form as the parameter. We already have all of the code for encoding and decoding available and this would give us even more extensibility than an array of strings for the long-term.

From Douglas Pearson on October 28, 2007 22:52:43

I meant to also say, we could still offer a method to parse the XML back as an array of strings -- so the client side could still just see it in that form.

***

Bob Marinier 2006-05-22: Make java debugger context menu not block trace printing

Start debugger
Load TOH
run
While running, right-click in trace window. Leave context menu up while
Soar runs.
When TOH completes, click somewhere to remove context menu.
Notice that the message "An agent halted during the run." doesn't get printed
until after the context menu is removed.