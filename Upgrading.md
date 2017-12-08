Upgrading to Twitter Kit 3.0
----------------------------

**NOTE:** It is important to note that **Twitter Kit 3.0 supports iOS 9+**. Please
do not upgrade to Twitter Kit 3.0 if your project needs to be built for
iOS versions less than 9.0.

**NOTE:** With Twitter Kit 3.0, changes have been made to how Twitter API keys are
managed. Please refer to [Upgrading from Fabric](https://dev.twitter.com/twitterkit/fabric) for details.

Twitter Kit 3.0 includes a number of new, changed, and removed methods
that must be taken into consideration when upgrading from 2.x. The
sections below outline these changes. A full list of changes can be
viewed in the [changelog](https://github.com/twitter/twitter-kit-ios/wiki/Changelog).

### Twitter Kit Initialization

If you had previously been calling
`[Fabric with:@[[Twitter class]]]` or
`Fabric.with([Twitter.self])` in your app delegate, you
will need to call
`Twitter.sharedInstance().start(consumerKey:consumerSecret:)`
instead. You will pass along the `consumerKey` and
`consumerSecret` for your Twitter app. See
Installation &lt;./installation&gt; for more information.

### Simplification of Log in methods

If you had been calling
`-[Twitter logInWithMethods:completion:]` or
`-[Twitter logInWithViewController:methods:completion:]`
methods directly, you can now use the simplified
`-[Twitter logInWithCompletion:]` and
`-[Twitter logInWithViewController:completion:]` methods
instead. There is no longer any need to specify
`TWTRLoginMethods` since all login calls now allow the user
to add another user (`TWTRLoginMethodWebBasedForceLogin` is
no longer required) and the login methods in Twitter Kit 3 all support
showing Twitter permission requests (including email, if your app has
enabled it).

### Search timeline result type

The `TWTRSearchTimelineDataSource` has received a new
`resultType` property to more closely match the standard
[Twitter Search API](https://dev.twitter.com/rest/public/search). This
replaces the existing `topTweetsOnly` Boolean property.

The new options to match the standard REST API are
`recent`, `popular`, or `mixed`,
with the default value being `mixed`.

### Removal of Twitter App Card support

The ability to compose app cards from the
`TWTRComposerViewController` has been removed. You had been
been creating app cards in your application, you can continue to use the
`TWTRComposerViewController`, but will have to provide your
image as an attachment to the Tweet, and add your App Store link to the
Tweet text. Please see [Twitter App
Cards](https://dev.twitter.com/cards/types/app) for more about app
cards, and Composing Tweets &lt;./compose-tweets&gt; for more about the
new composer.

If you are still using `TWTRComposerViewController`, note
that it is the responsibility of the developer to ensure that there is a
valid logged-in session in Twitter Kit. You can see further details
here: Composing Tweets &lt;basic-composer&gt; .

### Removal of Tweet detail view

Twitter Kit 3.0 now allows users to click hashtags, cashtags, and
mentions directly from within the `TWTRTweetView` without
requiring users to click into the
`TWTRTweetDetailViewController`. This new interaction will
open the Twitter iOS app by default if it is installed, and will call
`openURL:` to proceed to Safari if not. This will allow
users to get more context for the content of the Tweets they see in your
app.

If you had been using the
`TWTRTweetDetailViewControllerDelegate` you may instead
implement `[TWTRTweetViewDelegate tweetView:didTapTweet:]`
which allows developers to override the default behavior for tapping a
Tweet.