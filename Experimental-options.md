## New Document Selector

Default: Show

- Don't show new document selector, just create a blank document  
    `defaults write com.gingerbeardman.Stapler ShowNewDocumentSelector -bool false`

- Read the current value  
    `defaults read com.gingerbeardman.Stapler ShowNewDocumentSelector `

- Remove the current value  
    `defaults delete com.gingerbeardman.Stapler ShowNewDocumentSelector `

## Wait before testing Command key

Default: 100

- Set the delay to 200 milliseconds (0.2 seconds)  
    `defaults write com.gingerbeardman.Stapler CommandKeyDelay -int 200`

- Read the current delay value  
    `defaults read com.gingerbeardman.Stapler CommandKeyDelay`

- Remove the current value  
    `defaults delete com.gingerbeardman.Stapler CommandKeyDelay`

