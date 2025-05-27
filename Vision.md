## Background and Problem Description

This project is inspired by the web-based geography game "geoguessr", where you are shown random images from Google Street View and must guess exactly where in the world the image was taken by placing a pin on a map. There are several other projects that use the same concept and apply it to fictional worlds, such as various open-world computer games.

The purpose of this project is to create a website that is somewhat similar to these other sites in the basic gameplay, but allows users to both play and add their own maps. It would also be beneficial if users could vote on maps, which can help create a self-moderating system where maps can be sorted by positive votes and upvoted maps become more visible on the homepage.

## Users/Target Groups

The two main target groups for the platform are:

Creators who want to make their own geoguessr-like games for fantasy worlds, but who do not have the time or knowledge to code a framework for this from scratch. The platform makes it easy to create, update, and share their creations.

Those who want to play these creations.

## Market

The system this is inspired by allows a very limited number of free games and strongly encourages users to purchase a membership. This is due to high costs for Google's map API. It is possible to create your own "community maps", but as far as I know, you cannot add your own fictional maps; you must use a map of the earth. "Community maps" are also locked behind a paywall.

As mentioned, there are several sites that apply the same concept to fictional worlds, but as far as I can find, there is no site that allows users to add their own maps or locations to these sites.

Some sites use 360° images where you can even move the camera around the world, while others use regular static images. There is thus a market for both variants, and it would be interesting to allow users who create maps to choose between the two.

A points system with leaderboards is common. A multiplayer mode also seems popular.

Some sites allow users to play without creating an account, which is good for driving traffic by minimizing barriers to entry. But there are also significant advantages to having the option to create an account.

## Basic Requirements/Features/Unique Selling Points

- Allow users to upload maps and locations to these maps
- Allow users to play maps created by other users
- Ability to create an account and log in
- Ability to play, but not create maps, without creating an account
- No paywall
- Leaderboards

## Technology

### Backend

- Node.js - JavaScript runtime that the server runs on
- Express - Web application framework for Node.js
- MongoDB - To store user data and maps
- TypeScript

### Frontend

- HTML
- CSS
- TypeScript
- Leaflet - To create interactive maps
- Bootstrap - To simplify the design process of the website
