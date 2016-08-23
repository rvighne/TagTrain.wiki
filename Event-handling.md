Instances of `TagTrain` are event emitters. They support the following events:

# Supported events

*TODO: Describe the arguments that handlers for these events are called with.*

## add-tag

Triggered when a tag is successfully added by any means, e.g. [[addTag|Instance methods#addtag]].

## reject-tag

Triggered when an attempt to add a tag failed, either by the user or by through the API. See [[addTag|Instance methods#addtag]].

## remove-tag

Triggered when a tag is removed by the user.

## remove-all

Triggered when all of the tags have been removed at once, via the [[removeAll|Instance methods#removeall]] instance method.

## change

Triggered when the tags array changes.

# Instance methods

These are instance methods of `TagTrain` used to manage event handlers. They can be chained.

Assume `tagTrain` is an instance of `TagTrain` created in the manner described [[here|Creating a TagTrain]].

## on
    tagTrain.on(String event, Function callback) -> TagTrain

Registers `callback` to be called when `event` is triggered. Returns a reference to `tagTrain`.

## off
    tagTrain.off(String event, Function callback) -> TagTrain

De-registers `callback` from being called when `event` is triggered. Returns a reference to `tagTrain`.

## trigger
    tagTrain.trigger(String event, ...data) -> TagTrain

Invokes all event handlers registered for `event` with `tagTrain` as the `this` value and `data` as arguments in the order than the handlers were added (see [`on`](#on)). `data` is not passed as an array, but rather spread into arguments. Returns a reference to `tagTrain`.