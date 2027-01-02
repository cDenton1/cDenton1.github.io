---
title: "No Longer Streaming Music"
tags: [hidden-1, hidden-2, hidden-3]
read_time: "__ min read"
---

# No Longer Streaming Music

I have mentioned my iPod Shuffle previously in my post [Bring Back Old Tech](https://cdenton1.github.io/2026/10/17/Bring-Back-Old-Tech.html), and I'm going to talk about it again.

I have genuinely not enjoyed listening to music this much since I started streaming it. My music choices feel more meaningful, less like background music to avoid my thoughts, and like I have more of a connection with it.

In this post I'm talking more about my iPod setup and also touching on my love for burning CDs. I'm going over where I get the music, how I add it onto either my iPod or a blank CD, and what I have noticed so far over the last couple months.

## About

If you're curious to go more in-depth about what led me here in general and other things similar, check out my post [Bring Back Old Tech](https://cdenton1.github.io/2026/10/17/Bring-Back-Old-Tech.html). 

I'm going to try and keep it short and sweet here just so I'm not repeating so much. 

Throughout the years of streaming music I constantly ran into issues with the apps bugging out, just poor user experiences in-general to be honest, certain songs no longer being available after some time for whatever reason, and just less of an enjoyment to whatever music was in my playlist.

Yes, other apps may work better to fix the first two points but the other two will never change and this is something so many people are talking about: with the rise of streaming and digital media, **we own even less** and there is almost an oversaturation at times due to its **convenience**.

Back in about September or October I was reminded of the fact I still have my parents old iPod Shuffle and decided I would begin using it.

Now for the side of CDs, I was actually raised on them to an extent. Growing up that was how I listened to lot of music, even through high school. 

I had also experienced burned CDs too which I always thought was super cool, hearing people did that themselves and mixed whatever they wanted.

This is constantly something I think about, it's what led me to keep saying I was going to burn CDs for some of my friends, and finally have done so now that my old PC is up and running again (which will get its own post eventually).

It has taught me a lot, both from a technical side but also a more personal and habitual side.

## Streaming Vs. Self-Hosted Streaming Vs. Non-Streaming

I want to quickly list the pros and cons of each because I do understand why people prefer either side and these are points I've experienced but also constantly hear others mention.

I have broken it down into three groups as well because self-hosted streaming also offers somewhat of a combined experience of the other two, and it deserves to be mentioned. 

### Streaming

Examples: Spotify, Amazon Music, YouTube Music, Apple Music (not iTunes), and SoundCloud

| Pros | Cons |
| ---- | ---- |
| Easy to discover new music and artists | Oversaturation in music available at one time |
| Easy to share music with friends | Typically requires a subscription for a more "user-friendly" experience* |
| Convenient to use and access | You don't own any of the music you listen to |
| Can listen to just about anything | Music can be altered or removed at any point for any reason |
| Can be accessed just about anywhere on almost any system | Higher chance to listen to AI-generated music |

*some offer a free version but you get the absolute bare minimum of features which makes it almost always unbearable to use

### Self-Hosted Streaming

Examples: Jellyfin, Navidrome, and Plex Amp

| Pros | Cons |
| ---- | ---- |
| Perks of streaming but you own and control the music | Requires you to setup and manage it* |
| Typically no subscription costs depending on the setup | Inconvenient initial stage |
| Almost full-control over everything and often open-source software | |

*not a con for everyone, comes down to personal preference with convenience and how much work you want to put in 

### Non-Streaming

Examples: Physical media and dedicated music players

| Pros | Cons |
| ---- | ---- |
| You own the music | Not very convenient to setup and manage |
| One time cost and no subscriptions* | Requires having the device or system on-hand to use, no apps or sites |
| Built to last and often easily repairable | Typically older and proprietary systems, formats, and externals |
| Massive modding capabilities and communities | |

*modifications may require further costs but still can be cheaper in the long run

## Where to Get Music

Quick note, I'm not condoning piracy, only sharing tools out there for educational purposes. Use them at your own discretion.

Now to acquire music for any of this, here are a few ways I've done this or what can be done depending on the song or artist:

1. Buying and ripping CDs
2. Downloading from somewhere online (legally of course)
3. Buying digital downloads from artists on sites like [Subvert](https://www.subvert.fm/) or their own sites if they offer it
4. And not very common but simply just getting song files from your friends if they make music themselves

However you decide to acquire the music, you can then store the digital copies onto a PC, USB, external hard-drive, or pretty much anything so you can listen to your music beyond one method and access it easier. I will touch on another idea with this later too.

### Method 1 - Rip CDs

There are tons of places that sell CDs still believe it or not. 

For me personally I enjoy looking at thrift stores and second-hand stores. Not always a ton of great finds and typically a lot of older music, but it can introduce you to stuff you may have never heard. Also where my friend and I found two CD players in really great conditions that we both bought.

I believe Walmart may also still sells CDs in like the massive discount bins, or you could checkout a store like Sunrise Records if you have something like that in your area.

Another option is to buy from artists on their sites, a lot of current artists sell their albums as physical media, often including Vinyl, CDs, and sometimes even cassette tapes.

To rip the CDs once acquired you can use a command-line tool like [cdparanoia](https://www.xiph.org/paranoia/), old but reliable from what I've found so far. 

There are other options too like [abcde](https://abcde.einval.com/wiki/) which is just a front-end for cdparanoia, [Whipper](https://github.com/whipper-team/whipper), or [Asunder](http://littlesvr.ca/asunder/). I haven't touched these much but came across them when looking for options.

### Method 2 - Download Online

For downloading music online, depending on your source it will vary in what you might need. 

I found the the command-line tool [yt-dlp](https://github.com/yt-dlp/yt-dlp) to be the most versatile and works great. 

The GitHub repo will have more details, and an example of it looks like this: `yt-dlp -x --audio-format <mp3 or wav> "<playlist or song link>"`. 

### Method 3 - Buy Digital Downloads

I only recently started looking into buying digital downloads of songs. 

Subvert has introduced me to a lot of new artists, has outlined policies regarding AI usage, and isn't ran or funded by some mega-corporation, but a downside will be that it won't have majority of the artists you are probably looking for.

iTunes doesn't seem like a terrible option in this case but I don't have much experience with it and am unsure how much Apple actually pays-out to the artists.

### Method 4 - Song Files Direct from Artists

Lastly, this one is very niche but I have had some friends over the years who have experimented with creating music and even released some to streaming. 

These same friends also sent the files directly to me throughout their creation process to share it.

Those songs were still saved in my phone so I took the opportunity to convert and add them to my music library, especially now that most aren't available on streaming anymore.

### Extra Notes

No matter where I get the files I label them all consistently for easier storage and finding in the future: `[artist name] - [song title]`

And depending where you acquire the music the files might need further editing. Something like audacity is great for trimming down any extra snippets at the beginning or end if needed.

I typically do any of the ripping or downloading in a VM, trim there if necessary and then move to my preferred main location for storing.

## What I'm Doing

I no longer stream music on my phone as of early December, the app is still there while I work on transferring music from my playlists over to somewhere else but I listen to music solely on my iPod or CD player now.

I sit down with my laptop and take some time every once in a while to get more songs, tweak the playlist on my iPod, and plan out more mixes to burn on another CD. 

I constantly hear about how people think that it's tedious or inconvenient but I make it an activity for myself and have fun with it.

### iPod Shuffle

The iTunes app is downloadable on Windows so I just plug in my iPod and launch it. 

If it's your first time, iTunes might be able to recognize the device and then download the required dependencies, otherwise I think it offers some help within the app to do so.

Once I have decided whatever music I want to add and I have the files, I drag them into my playlist on the app, adjust the file name so the artist is in it's own column, and bam I'm done.

I do this every once in a while with at least roughly 10 songs, so it's not as quick but I like to do it and it gives me the chance to see if there is anything I might no longer want on it as well.

This little device has about 2GB of space which can hold a surprising amount of music and I have never felt like it wasn't enough. 

The battery also lasts me weeks at a time as I only ever really listen to music on the bus if I'm not reading, or while working on homework if I don't have access to my CD player.

### Buying and Burning CD's

I bought a stack of blank CDs so I can burn whatever music I want onto them but I also do buy typical, regular, CDs when possible. 

Typically I burn mixes, as it gives me some variety but also something I can share with friends which I think is cool; feels more personal than a Spotify playlist and I enjoy getting to physically make the cover art. 

My PC has a built in disc reader but if you are using a newer system you probably don't have one, buying an external disc reader will also work just fine.

I use the application [Brasero](https://en.wikipedia.org/wiki/Brasero_(software)). I had to download it via the command `sudo apt install brasero`, but it does launch with an user interface.

Once open, I select new audio project and I can drag my song files into it directly. Then the order can be rearranged and details can be entered for the song name and artist, which some CD players may be able to read and display.

I do not always follow the estimated time and blank CD space listed at the bottom, as it seems to be inconsistent for me and I have yet to run into any issues with going over.

I figured out quickly that a couple default settings will cause issues when burning and some dependencies initially do not have the required permissions. This [thread](https://bugs.debian.org/cgi-bin/bugreport.cgi?bug=614784) was very helpful with troubleshooting and fixing those.

I also unfortunately learnt the hard way that cancelling a burn within a certain amount of time before it actually starts can still screw up an entire disc. Unsure if it was just because of the type of CD I used but RIP to it.

### Self-Hosted Streaming

Going back to when I mentioned a music library earlier, all the music I have acquired while doing all this these last couple months has been stored on a USB stick and my PC for further keeping. 

Even if I eventually remove it from my iPod, I still want to have it somewhere, otherwise I have the same habits as my streaming but without either of the pros.

This also then leads into the possibility of self-hosted streaming. 

Anyone can up something like Navidrome on old hardware or an online hosting service and configure it so you can access it from your phone, will give you the pros of streaming and physical media without a handful of the cons from either.

I haven't done this yet but I have been messing around with both Navidrome and Jellyfin recently while on break. Big project for the future but I love seeing other people doing it and sharing their experiences with it.

## What I've Learnt

I have been introduced to various programs and processes throughout all of this. 

Reminding me just how much fun it is to go down the rabbit hole of setting these up, learning and completing each step, and then combining them all together into a final project you can enjoy for a very long time.

During this I actually learnt the difference between types of CDs, specifically CD-R and CD-RW, which was pretty cool.

|CD-R|CD-RW|
| -- | --- |

## Why I'm Doing It

## Conclusion
