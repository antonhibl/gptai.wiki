# Prompt Engineering

## A simple example

*Appending a context argument to a query to design it for some purpose*

In this example, one way the user might consider extending GPTAI might be by adding a modified function to their config which prompts them for a string(or one that they just pass to it). Then it creates an enhanced prompt from a template you could design for your purposes. This specific example uses this idea to generate a storyboard from input text:

```
(defun storyboard (story-str)
  "Storyboard the input string using a GPT model.
Argument STORY-STR input prompt with story description, characters, etc."
  (interactive
  ;; prepare context string
  (list (read-string "Story Description: ")))
  ;; if run interactively
  (setq storyboard-string "Storyboard the following:")
  ;; combine input with context string
  (setq prep-story-str (concat storyboard-string story-str))
  ;; send the query
  (gptai-send-query prep-story-str))
```

an example of using this and it's output:

```
(storyboard "a cat meets cthulhu when the tardis saves him out of nowhere.")
```

> Act 1:
> The cat is walking through a dark forest, seemingly lost and alone. Suddenly, a mysterious blue box resembling a police call box materializes in front of the cat.

> Act 2:
> The cat cautiously approaches the box and peers inside. To its surprise, a tall, tentacled creature with an alien face emerges from the box. The creature is Cthulhu.

> Act 3:
> The cat is terrified and runs away, but is quickly scooped up by Cthulhu. The cat struggles to escape, but Cthulhu's grip is too strong.

> Act 4:
> Suddenly, the box emits a loud whirring sound. The cat looks around in confusion as the box begins to glow brighter and brighter.

> Act 5:
> The box opens and a bright light fills the area. The cat is surrounded by the blue box and is now safe in the care of the Doctor and the TARDIS. Cthulhu is nowhere to be seen. 

> Act 6:
> The cat looks around, relieved and happy to be safe. The Doctor and the TARDIS have saved the cat from Cthulhu's grasp.


***

## A More Advanced Example

*Appending multiple contextual arguments to an input query string to specially design it for a purpose.*

In this example, I use the same idea but extend it, appending even more contextual strings to the input prompts, allowing for even more customization and prompt engineering extensibility options. Use this as a sort of template for how you might implement this sort of prompt engineering in your own config:

```
(defun advanced-storyboard (story-str context-str &optional characters locations
                                                            tone)
  "Storyboard the input string using a GPT model, add additional context, etc.
Argument STORY-STR input prompt with story description, characters, etc.
Argument CONTEXT-STR additional context to the story.
Argument CHARACTERS characters in the story.
Argument LOCATIONS locations in the story.
Argument TONE overall tone of the story."
  (interactive
   ;; prepare context strings
   (list (read-string "Story Description: ")
         (read-string "Additional Context: ")))
   (setq storyboard-string "Storyboard the following: ")
   (setq context-string "Additional Context: ")
   (setq char-string "Characters: ")
   (setq location-string "Locations: ")
   (setq tone-string "Tone: ")
   ;; if interactively called
   (if (called-interactively-p 'any)
       ;; then
      ((setq storxt-str (concat context-string context-str))
       (setq prep-story-str (concat storyboard-string story-str storxt-str))
       (gptai-send-query prep-story-str))
       ;; else
     ;; add optional args
     (concat char-string characters)
     (concat location-string locations)
     (concat tone-string tone)
      (setq storxt-str (concat context-string context-str))
      ;; combine all strings
      (setq prep-story-str (concat storyboard-string story-str storxt-str
                                                     char-string location-string
                                                     tone-string))
      ;; send query with gptai functionality
      (gptai-send-query prep-story-str)))
```

here is an example of how you might use this, and it's output:

```
(advanced-storyboard "a battle between elder gods." "the heavens bend and break
as space ripples between the clash of the old ones." "cthulhu, nyarlathotep, and
dagon." "deepspace asteroid field between imploding celestials." "epic.")
```

> Characters:
> - Elder God 1
> - Elder God 2

> Locations:
> - A realm between the heavens and the otherworld, made up of swirling clouds and chaotic energy 

> Tone: 
> - Fearful anticipation, as the two Elder Gods clash with unfathomable power 

> Scene 1: 
> We open to a wide shot of the realm between the heavens and the otherworld. All is still, the clouds and energy swirling in a peaceful dance. 

> Scene 2:
> The peace is broken by a loud rumble, and the screen zooms in on Elder God 1, a figure of tremendous power, descending from the heavens. 

> Scene 3: 
> Elder God 2 appears, an equally powerful figure, rising from the depths of the unknown. The two face off, their respective forces gathering around them. 

> Scene 4: 
> The two Elder Gods clash, their powers colliding and creating ripples in space. The heavens bend and break as their might is unleashed. 

> Scene 5: 
> The battle continues, the two Elder Gods matching each other blow for blow. The energy of their clashes create aetheric storms that spread across the realm. 

> Scene 6: 
> The two continue to fight, their powers intensifying as the battle moves on. In the end, one of them prevails, the other retreating into the unknown. 

> Scene 7: 
> The victorious Elder God stands tall, surveying the realm they have just conquered. The chaos of the battle fades, and the realm returns to its peaceful state.