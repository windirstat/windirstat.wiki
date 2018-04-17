# This page explains how to file an issue (or even a feature request)

In brief the process is as follows:

1. *Please* read Simon Tatham's excellent article [How to Report Bugs Effectively](Issues/How_to_Report_Bugs_Effectively)
    * Pretty please! Pretty please with sugar-coating and a cherry on top. Really, *please* do it. It will benefit you *and* me and save frustration and lifetime at both ends.
2. Try to reproduce the observed behavior yourself and record the steps.
    * If you happen to work on Windows 10 there is a dedicated tool that can help recording these steps, aptly named "Steps Recorder" (`psr.exe`). Not sure if it's also available on Windows 8 and 8.1. Try it out.  
    ![Steps Recorder on Windows 10](images/Issues/StepsRecorder.png)
    * If you happen to work on Windows 7 or newer, there's always the "Snipping Tool" (`SnippingTool.exe`) which you can use to include screenshots of issues you encounter. Please be mindful of what you share, as our issue tracker is public!  
    ![Snipping Tool on Windows 10](images/Issues/SnippingTool.png)
3. File an issue in our [issue tracker](//windirstat/windirstat/issues/new) either after logging in with your Bitbucket account or anonymously.
    * Include some basic information from the summary page of `msinfo32.exe`.
    * If you are logged in, you will receive notifications whenever someone works on the ticket. It will also allow two-way communication, in case more information is required - even though you have read Simon's article and followed his advice, of course ;)

You believe WinDirStat caused a blue-screen (system crash) on your computer? [This might help](Issues/BSOD) shed light on the issue. And by the way, it didn't. Promised!

## "Bugs"

I know people still tend to use the term *bug*, and I won't hold it against you if you do, but I prefer to use the term *defect* instead of *bug*.

The issue with *bug* is that it seems to refer to *everything* from the cause to the symptom. That of course is not an optimal situation for a process (i.e. finding the defect) that requires clear terminology.

Andreas Zeller points it out in his awesome book "Why Programs Fail" (2nd ed., ISBN: 978-0-12-374515-6). There are four stages from defects to failures (the bold parts are quoted from the book):

1. **The programmer creates a defect**.
    * A defect can be a wrongly implemented feature, unforeseen changes elsewhere having an effect on a particular piece of code, changes in interfaces between modules and so on.
2. **The defect causes an infection** (of the program state).
    * An infected program state means that the program states differs from what programmer intended.
3. **The infection propagates**.
    * The propagation may lead to subsequent infections or to no symptoms at all.
4. **The infection causes a failure**.
    * In the words of Andreas Zeller: *A failure is an externally observable error in the program behavior. It is caused by an infection the program state.*

So now you see why I personally refrain from the term bug. I prefer *issue* as a neutral term to refer to some problem that a user of my software has encountered, which wasn't necessarily a failure. For the *causes of failures* I prefer the unambiguous term *defect*, though.
