To make copywriting changes:

1. Open [https://github.com/mozilla/openbadges.org/wiki/copywriting](https://github.com/mozilla/openbadges.org/wiki/copywriting) in one window or tab.

2. In another window or tab, open the [template directory](https://github.com/mozilla/openbadges.org/tree/copywriting/templates).

3. Click on the filename of a template you want to edit. Then, click *Edit this file*.

4. Make the changes you'd like to see.

5. Add a meaningful commit message describing your change.

6. Reload https://github.com/mozilla/openbadges.org/wiki/copywriting to see the effects of your change.

7. Repeat steps 4-6 until you're happy with the changes you've made.

8. Issue a **pull request** to request that your changes be made to the live site. You'll need to set it up as follows (feel free to ask a developer for help):
<table>
<tr><td>Base branch</td><td>Head branch</td></tr>
<tr><td>mozilla/openbadges.org@development</td><td>mozilla/openbadges.org@copywriting</td></tr>
</table>

## Issuing a Pull Request
1. Click the **Pull Request** button in the upper right, just under your username. (Or just [click here](https://github.com/mozilla/openbadges.org/pull/new/development).)
2. Click the **Change Commits** button on the top right.
3. In the left-hand **Base branch** box, select *mozilla/openbadges.org* from the drop-down, and change the textbox to *development*.
4. In the right-hand **Head branch** box, make sure the drop-down says *mozilla/openbadges.org* and change the textbox to *copywriting*.
5. Click **Update Commit Range** at the bottom right.
6. The next screen should say something like: "You're asking **mozilla** to pull 1 commit into **development** from **copywriting**"
7.  The **Commits** tab should show only your changes. If so, click **Send Pull Request** from the **Preview Discussion** panel, and you're done.