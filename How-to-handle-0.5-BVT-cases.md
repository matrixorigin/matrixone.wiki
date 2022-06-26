On Monday morning, please search github issues that is assigned to you, with tag bvt, in milestone 0.5.   You need to look at each issue and do the following,

1. If you believe it should not be in 0.5, contact JinHai, YingFeng, or Tian Feng.   We will decide if this is indeed not in 0.5 and move it to 0.6.   But please don't move an issue out of 0.5 without approval.

2. For 0.5 bugs, you need to work on it and fix.   Fix code and expected result files.  After fix and verification, you should remove the issue tag in the test file.   Once you removed the tag, this test case will be run as part of the checkin test.   There may be more than one bvt test that is associated with the issue.   You should remove as many tags as you fixed in this PR.

3. Your PR may fix an issue but a test still fails, due to another bug.   In this case, find the issue of the bug and update test case to associate with it.   If you cannot find an issue, contact JinHai, YingFeng or me, we may need to create a new bvt issue and associate it.

4. After you have removed all tags of an issue from all bvt tests, VERIFY (grep -r) bvt is clean, THEN, reassign the issue to Su Dong, adding a comment to request him to close.   You cannot close bvt issue by yourself.

5. Estimate if you can finish all your work by end of the week (7/1).  If you believe that is too much work, contact Jinhai or me.  We will try to rebalance work.  And between developers, it is OK to ask for and offer help.  Do NOT sign on too many works that you cannot finish on time.

6. After you have finished all your bvt work, take a look at non bvt issues assigned to you in 0.5 milestone.   Fix those.   If any has been fixed by bvt work, resolve it as dup.  If it is not tracked by bvt, you must add unit test or a new bvt test to cover your fix.   You can close non bvt issues by yourself, ONLY IF you are sure the fix is complete and correct, and have a test case.

