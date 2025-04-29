# Rails Darkmode

hi I'm John batty so headless UI 2.0
just came out from Tailwind Labs uh I
love Tailwind CSS and I like using those
components when I can so I thought maybe
I could use this switch in one of my
to-do apps that I'm working on I don't
use react in this moment and I don't
really want to but I'm wondering if
maybe I can just use taen CSS and stimus
JS to get the same interactivity without
having to add react and kind of
complicate my front end so follow along
as we see if we can do
Headless UI
this headless UI is great brand new
version we're looking at the switch down
here and you can see you just click it
it goes back and forth um it's kind of
completely unstyled but it gives a
little bit of uh CSS that we can use the
class names so some of these classes
here we see the switch uh and when I
come to a problem like this um you know
not obviously using jsx I'm not using
this framework here where I have to have
a switch component so I like to go
straight to the HTML and we'll just use
our selector find this so if you look at
it it's just a button and a span and if
we kind of
follow it's actually real cool it's
using CSS properties uh where if it's
checked it will change it and then and
there's a nice CSS transformation so
pretty um very simple in terms of what
this is I definitely think we can just
have a stimulus controller that toggles
some State and gets the uh the component
to move back and forth again I've got my
to-dos here we will get
that


```
./bin/rails g stimulus switch
```
```
import { Controller } from "@hotwired/stimulus"

// Connects to data-controller="switch"
export default class extends Controller {
  connect() {
  }
}
```

```
  <button
  data-controller="switch"
```
```
  <button
  data-controller="switch"
  class="group relative flex h-7 w-14 cursor-pointer rounded-full bg-white/10 p-1 ease-in-out focus:not-data-focus:outline-none data-checked:bg-white/10 data-focus:outline data-focus:outline-white"
   id="headlessui-switch-:R16:"
    role="switch" 
    type="button" tabindex="0" 
    aria-checked="false" 
    data-headlessui-state=""

      data-action="switch#toggle">


```

running and it's just real simple it's a
name checkbox that goes on and off and
what I think I want to do is change
this check box to a switch okay so we're
going to come over here open the
developer console select this
toggle and just copy
and we come over to our
to-do drop it in there let
me make this look a little
nicer bunch of great things in here
especially the class a headless State
this little span is the circle that's
going to go back and
forth see we got we come over here you
can see we got our little toggle right
there now what I want to do is generate
a controller so we'll
go then rails G
stimulus we'll just call it switch
now we got a nice controller here data
controller switch copy that okay so
we're going to put that on the
button we have access to the button
because it's the element that the
controller is attached
to uh if we look at what they're doing
they're just actually
toggling it's real simple they're
adding data Property Data checked and
that's what's going to toggle this over
so I think we can do that pretty quickly
but we do need an
action in order to receive those events
so we'll call this data action
switch
toggle save
that save that come over the switch
Toggle Action
controller
let's bring that to toggle
first let's see constant.
log data
set just to see what's
there console so Dom string controller
switch head estate UI the action great
so we need to put a checked value into
their toggle so when they toggle it what
we want to do is
check for that data set value so if this
element data set checked so if there is
the check. value on there use the delete
element otherwise we will add that
and now you can see that it moves back
and forth so that's um that's pretty
sweet we got that with that little
toggle let's go ahead and change the
background and we can get rid of a
couple things so we don't need the ID
here it is a switch button tab
index don't need this headl UI state
do is make this nice
blue so now it shows
up it goes away so let's change this to
Blue
down make it a
little
darker very
cool okay so that's the toggle now um if
we look at this where am I I've got
my obviously my switch right here but
it's not connected to that checkbox so
it' be really great if there was a way
to have the two kind of coordinate
and what I'd like to do is use the
outlets method that stimulus has where
we can actually have one controller talk
to another controller I'm going to do a
little trick where we actually don't
need that second controller but we
stimulus treats it as one so the first
bit if you look at this we need a way to
contact
this we look and we can do that with a
CSS selector and so it has an idea of
to-do completed
but uh we've actually got two to-dos and
there's going to be two IDE
is
that one and to do completed so we have
to change this IDs get this to work
better and so we can do ID and just do a
string
here so we'll make Dom ID of the to-do
that'll give us a nice string right
there and then we'll do uh completed
sa that change it and now if we look at
this its ID is going to be to do one
completed and if we look at this one
it's going to be to-do to completed so
we got two different IDs that we can
talk to and so the way that the outlets
work is your One controller is looking
for another controller and it bases it
on the controller attribute data
controller and on ID so what we can do
here is we'll just do
controller we'll name it input
but we don't actually have to create
that controller because it's it's kind
of a it's just looking for this data
attribute in the on it's
Dom then what we can do here is make an
outlet so
data
switch input Outlet so that
is and then it's going to be the
name it's going to be an ID so we use
the
hashtag we'll do Dom ID for the
to-do
completed and so the way the outlets
work the switch is the current
controller and then input's going to be
the name of the other controller we're
trying to talk to and then Outlet tells
us what's there we'll come over here
we'll put a
input and what we want to do before we
mess with anything is we want to check
to see if we have that output so let's
just do quick cons.
log
input has because it's a way to test to
see if it's there so refresh this come
to my
console and we do have that 12 we do
have that output and so that outlet has
an element and so if you want to see it
we can even lock that
so we know we have it so we're do input
output element input Outlet element and
that's that input right there that to do
so real cool we can do
okay now we've got the stimulus a button
it's a switch here toggling that's
actually talking to another element
right
there very cool stuff and let's see
let's make our to-do here so
we can say
if to do.
[Music]
completed and so now it matches what's
on our screen like that
so thank you so much for following along
Outro
as you can see headless UI is really
cool gives you some great functionality
and we can toggle that button with a
little bit of stimulus and I think the
coolest part here is actually using the
outlet API that stimulus provides to
talk to other things on the HTML that
are not part of that parent structure of
the controller so again like that uh
checkbox is not a a child of our uh
switch controller it's somewhere else on
the page and so we can use that outlet
API to actually talk across the page and
I think that's a really cool feature
that I can't wait to add more through my
apps thanks for following along make
sure you like comment or subscribe we're
all three and you can find the tutorial
for the whole thing on on rails. blog
thanks for folling along