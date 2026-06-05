#!/bin/bash

BELL_SOUND="bell.mp3"  # Ensure bell.mp3 is in the same directory

# Use `gum` to display a stylish menu for selecting meditation duration
minutes=$(gum choose --header "How many minutes do you want to reflect on today?:" "1" "5" "10")

# If the user cancels, exit
if [ -z "$minutes" ]; then
    echo "Meditation cancelled."
    exit 1
fi

# Play starting bell
afplay "$BELL_SOUND"

# Wait for the full duration
sleep $((minutes * 60))

# Play ending bell
afplay "$BELL_SOUND"

# Display a stylish completion message
gum style --border double --margin "1" --padding "1" --border-foreground 212 "We are all walking each other home."
