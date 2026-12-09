# Utah Hive public meetings — GitHub migration

Target: Weber-County-Hive/-weber-county-hive-index (main branch). This is the Master Index, not the Money-Flow Ledger.

1. Copy the meetings/ directory into the existing repository; do not replace any other files.
2. Add this card to the existing Start Here grid in index.html, alongside the other navigation cards:
   
   <a href="meetings/" style="display:block;text-decoration:none;color:#1a1508;background:#faf7ef;border:1px solid #ddd6c4;border-left:6px solid #d4af37;border-radius:8px;padding:14px 16px"><b style="font-size:1.15rem">Public meetings</b><br><span style="font-size:.95rem">Upcoming meetings, online access, agendas, archives and contacts</span></a>

3. Optionally add <a href="meetings/">Public meetings</a> to the existing slim navigation bar, preserving all original links.
4. Verify GitHub Pages deployment and test both directions of navigation, search, archive and official notice links.
5. Update meetings/meetings.json with verified official notices; preserve past entries. Never delete existing index content.

Expected location after deployment: https://weber-county-hive.github.io/-weber-county-hive-index/meetings/

No changes to the remote repository were made: current GitHub access is read-only.
