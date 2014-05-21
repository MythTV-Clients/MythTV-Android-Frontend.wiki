Outline features, functions of the Program Guide

## Goals
* Load Program Guide so that a single, sortable, searchable listing can be provided
 * List search fields
* Listing grid shows minimal detail for time and channels selected
 * Title
 * Subtitle
 * Some form of grid/highlight to show current status
* Listing details shows full episode details
 * Watched
 * Recording/Will Record (0.28 will include translated record status)
 * Original Air Date
* Provide the ability to schedule recordings
* Listings can be globally searched from the ActionBar

## Assumptions
* Multiple channel sources can exist
* Channels can be hidden per channel source
* Proper configuration for the same channel on multiple sources is to have the MythTV DB channum and callsigns set the same
 * Consider displaying ONLY visible channels (non optional, based on BE settings)
 * In 0.28-pre, the visible flag isn't send unless Detail=true is set AND, 
 * invisible channels won't be returned. New rule, don't send Detail=true.

## Screen Flow
Outline screen workflow across various sizes

### Phone

### Tablet
