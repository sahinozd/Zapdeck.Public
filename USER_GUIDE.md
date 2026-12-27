# User Guide

How Zaptuner works, from the first start to recording.

- [First start](#first-start)
- [The remote](#the-remote)
- [Watching a channel](#watching-a-channel)
- [TV guide](#tv-guide)
- [Movies and series](#movies-and-series)
- [Recording and reminders](#recording-and-reminders)
- [Making it your own](#making-it-your-own)
- [Playlists](#playlists)
- [Backup, or a new TV box](#backup-or-a-new-tv-box)
- [When something doesn't work](#when-something-doesnt-work)

## First Start

Zaptuner comes without channels. On the first screen you choose one of these:

- **Log in to your provider** with the address, user name and password of your Xtream Codes subscription.
- **Use an M3U playlist** with only its address. That gives channels, and a guide when the playlist has one, but no movies and series.
- **Try the demo** to look around without a login.

Loading everything can take a few minutes the first time. You can already use the app while it loads.

> [!TIP]
> Many providers have tens of thousands of channels. Choose yours in **Settings → Channels and movies → Countries**.

## The Remote

| Button | While watching a channel | While watching a movie or episode |
| --- | --- | --- |
| OK | Show the buttons | Pause |
| Hold OK, or Menu | Options: sound, subtitles, quality, sleep timer | The same |
| Left / right | Channel list / programmes | 10 seconds back / forward; hold to go faster |
| Hold left / right | TV guide / last watched channel | |
| ⏪ / ⏩ | Back / forward | 10 seconds back / 30 seconds forward |
| Play/pause | Pause or play; hold to stop | The same |
| Up / down | Next / previous channel | Details / bottom menu |
| Numbers | Go to that channel | |
| Back | Main menu | Main menu |

**Hold OK** almost anywhere, on a channel, a group or a programme, to see what else you can do with it.

Would you like other buttons? You can change them in **Settings → Remote**.

## Watching a Channel

![The buttons while watching a channel](images/player.png)

- **Buttons:** press OK. Left and right go from button to button, up goes to the timeline, down to the bottom menu, and Back closes them.
- **Pause and rewind:** you can go back up to half an hour, from the moment you opened the channel. Change that in **Settings → Playback → Pause and
  rewind channels**, up to 2 hours. If your provider has catch-up for the channel, you can go back to the start of the programme.
- **Stop:** use the Stop button, or hold play/pause.
- **Small window:** hold OK and choose **Small window** to go on watching while you use other apps.

## TV Guide

![The TV guide](images/guide.png)

- **OK** plays a channel, or a programme that is over. Channels with ↺ can be watched back.
- **Hold OK** on a programme to record it, set a reminder or watch it from the start.
- **Left** opens the list of groups. Once more goes to the main menu.
- **Hold left** to go back in time. **Back** returns to now.
- **Settings → TV guide** sets how many channels and hours fit on the screen. You can also add a guide of your own there, from an XMLTV address.

## Movies and Series

- Press OK on something under **Continue watching** to go on where you stopped. Hold OK to open its page.
- Near the end of an episode, a card shows the next one. OK starts it at once, and Back stops after this episode. If you do nothing, it starts by itself.
- You can change that in **Settings → Playback**.

## Recording and Reminders

- **Record now:** press OK while watching, then **Record**.
- **Record later:** hold OK on a programme in the guide.
- **Record every episode:** choose this in the same menu to record a programme every time.
- Everything you recorded or planned is under **Recordings** in the main menu.
- An hour of Full HD takes about 2 to 3 GB. **Settings → Recording and reminders** lets you save to a USB drive.

> [!IMPORTANT]
> - **Android 14 and newer:** allow **Settings → Recording and reminders → Start on time**. Without it, recordings and reminders can come late or not
>   at all while the app is closed. You have to allow it again after installing the app anew.
> - **Android 15 and newer:** Android allows 6 hours of recording a day while the app is closed. Opening the app gives you another 6 hours.
> - **Removing the app** deletes the recordings on the TV box.

Many subscriptions allow only one connection. Watching one channel while recording another may then not work.

## Making It Your Own

- **Favourites, own groups, order and hiding:** hold OK on a channel or group.
- **Name, logo and guide of a channel:** hold OK on it and choose **Name, logo and guide**.
- **PIN:** set one in **Settings → PIN and 18+**. Then hold OK on a group and choose **Ask for the PIN**. Leaving the app locks it again.
- **Colours and background:** **Settings → Appearance**.
- **Start with the last channel:** **Settings → Playback**.

## Playlists

You can add more playlists or logins in **Settings → Playlists → Add a playlist…**. Movies and series only come from your main login.

## Backup, or a New TV Box

A backup has your settings, favourites, history and planned recordings. It does **not** have your login, PIN, extra playlists or recordings.

1. On the old box, open **Settings → Backup → Backup on a computer or phone…**. Open the address on the screen on a computer or phone in the same network,
   and download the backup.
2. Install Zaptuner on the new box and log in.
3. Add your extra playlists in the same order as before, so that your favourites match.
4. Open the same page in **Settings → Backup** on the new box, and put the file back.
5. Set your PIN again, and allow **Start on time** on Android 14 and newer.

The app also makes a backup on the TV box every day, but that one is gone when you remove the app.

## When Something Doesn't Work

| Problem | Try this |
| --- | --- |
| Can't log in | Check the address, user name and password. Ask your provider whether the subscription still works |
| A channel is black or says "no picture" | Some channels send no picture. Channels for matches often only do so during the event |
| A channel stutters | **Settings → Playback → Buffer → Large** |
| It stops when somebody else starts watching | Your subscription probably allows only one connection at a time |
| The guide is empty for a channel | Hold OK on the channel → **Name, logo and guide**, or add another guide in **Settings → TV guide** |
| A recording started late | Allow **Settings → Recording and reminders → Start on time** |

Still stuck? [Open an issue](https://github.com/sahinozd/Zaptuner.Public/issues/new/choose). Issues are public: never write the address, user name or
password of your provider in them, and hide them in pictures.
