# Personalising the invitation
All invitation content is in public/wedding-config.json. Change the names, song, backgroundPhoto, and each event's time, venue, video, and poster there. Put replacement files in public/media and use paths such as /media/my-song.mp3. Upload your own licensed song and wedding clips; MP4 H.264 video and MP3 audio work well on phones. Use short, compressed landscape clips. The original instrumental melody and animated venue-photo clips are starter media, not footage of the couple. The general background uses a stock celebration photograph until a couple photo is provided.

Dates currently assume Mehndi 18, Barat 19, and Walima 20 December 2026. All three events are set for 7:00 PM. Their venues and event times can be updated in the event entries above. The countdown starts celebrations at midnight Pakistan time on December 18; edit countdownTo with +05:00 once the actual start time is known.

Share the main site URL to show all three events. For event-specific invitations, add `/mehndi`, `/barat`, or `/walima` to the URL. For guests invited to two events, use `/mehndi-barat`, `/mehndi-walima`, or `/barat-walima`. These links hide events outside the selected invitation, but this is a display restriction only: anyone who changes the URL can view another invitation.

After changing files, rebuild and redeploy. This works for all guests; files are not kept only in your browser. There is no RSVP.
