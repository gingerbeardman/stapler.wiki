## Wait before reading Command

- Set the delay to 200 milliseconds (0.2 seconds)  
    `defaults write com.gingerbeardman.Stapler CommandKeyDelay -int 200`

- Read the current delay value  
    `defaults read com.gingerbeardman.Stapler CommandKeyDelay`

- Remove the delay value  
    `defaults delete com.gingerbeardman.Stapler CommandKeyDelay`

