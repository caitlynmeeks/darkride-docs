---
title: "location"
description: "The location API provides facilities related to your current location in the metaverse."
---

# location

<div class="api-kind" v-pre><strong>Namespace.</strong> Can be used in: client scripts, entity scripts, avatar scripts, agents.</div>

<div class="api-text" v-pre><p>The <code>location</code> API provides facilities related to your current location in the metaverse.</p>
 <h3>Getter/Setter</h3>
 <p>You can get and set your current metaverse address by directly reading a string value from and writing a string value to the <code>location</code> object. This is an alternative to using the <code>location.href</code> property or other object functions.</p></div>

## Properties {#properties}

<div class="api-table" v-pre><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>domainID</code></td><td><a href="Uuid">Uuid</a></td><td><p>A UUID uniquely identifying the world you're visiting. Is <a href="Uuid">Uuid.NULL</a> if you're not connected to the world or are in a serverless world. <em>Read-only.</em></p></td></tr>
<tr><td><code>worldName</code></td><td>string</td><td><p>The name of the world you're connected to. <em>Read-only.</em></p></td></tr>
<tr><td><code>worldAuthor</code></td><td>string</td><td><p>The author's username of the world you're connected to. <em>Read-only.</em></p></td></tr>
<tr><td><code>worldDescription</code></td><td>string</td><td><p>The description of the world you're connected to. <em>Read-only.</em></p></td></tr>
<tr><td><code>hostname</code></td><td>string</td><td><p>The name of the world for your current metaverse address (e.g., <code>"DomainName"</code>, <code>localhost</code>, or an IP address). Is blank if you're in a serverless world. <em>Read-only.</em></p></td></tr>
<tr><td><code>href</code></td><td>string</td><td><p>Your current metaverse address (e.g., <code>"hifi://domainname/15,-10,26/0,0,0,1"</code>) regardless of whether or not you're connected to the world. Starts with <code>"file:///"</code> if you're in a serverless world. <em>Read-only.</em></p></td></tr>
<tr><td><code>isConnected</code></td><td>boolean</td><td><p><code>true</code> if you're connected to the world in your current <code>href</code> metaverse address, otherwise <code>false</code>.</p></td></tr>
<tr><td><code>pathname</code></td><td>string</td><td><p>The location and orientation in your current <code>href</code> metaverse address (e.g., <code>"/15,-10,26/0,0,0,1"</code>). <em>Read-only.</em></p></td></tr>
<tr><td><code>placename</code></td><td>string</td><td><p>The place name in your current <code>href</code> metaverse address (e.g., <code>"DomainName"</code>). Is blank if your <code>hostname</code> is an IP address. <em>Read-only.</em></p></td></tr>
<tr><td><code>protocol</code></td><td>string</td><td><p>The protocol of your current <code>href</code> metaverse address (e.g., <code>"hifi"</code>). <em>Read-only.</em></p></td></tr>
</tbody></table></div>

## Functions {#functions}

<div class="api-entry">

### canGoBack {#canGoBack}

```js
location.canGoBack()
```

<div class="api-text" v-pre><p>Checks if going back to the previous location is possible.</p></div>
<div class="api-returns" v-pre><strong>Returns:</strong> boolean <p><code>true</code> if going back is possible, <code>false</code> if it isn't.</p></div>

</div>

<div class="api-entry">

### canGoForward {#canGoForward}

```js
location.canGoForward()
```

<div class="api-text" v-pre><p>Checks if going forward to the next location is possible.</p></div>
<div class="api-returns" v-pre><strong>Returns:</strong> boolean <p><code>true</code> if going forward is possible, <code>false</code> if it isn't.</p></div>

</div>

<div class="api-entry">

### copyAddress {#copyAddress}

```js
location.copyAddress()
```

<div class="api-text" v-pre><p>Copies your current metaverse address (i.e., <code>location.href</code> property value) to the OS clipboard.</p></div>

</div>

<div class="api-entry">

### copyPath {#copyPath}

```js
location.copyPath()
```

<div class="api-text" v-pre><p>Copies your current metaverse location and orientation (i.e., <code>location.pathname</code> property value) to the OS clipboard.</p></div>

</div>

<div class="api-entry">

### goBack {#goBack}

```js
location.goBack()
```

<div class="api-text" v-pre><p>Takes you back to the previous location in your navigation history, if there is one.</p></div>

</div>

<div class="api-entry">

### goForward {#goForward}

```js
location.goForward()
```

<div class="api-text" v-pre><p>Takes you forward to the next location in your navigation history, if there is one.</p></div>

</div>

<div class="api-entry">

### goToEntry {#goToEntry}

```js
location.goToEntry(trigger)
```

<div class="api-text" v-pre><p>Takes you to the default "welcome" metaverse address.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Default</th><th>Description</th></tr></thead><tbody>
<tr><td><code>trigger</code></td><td><a href="#LookupTrigger">location.LookupTrigger</a></td><td><code>StartupFromSettings</code></td><td><p>The reason for the function call. Helps ensure that user's location history is correctly maintained.</p></td></tr>
</tbody></table></div>

</div>

<div class="api-entry">

### goToLastAddress {#goToLastAddress}

```js
location.goToLastAddress()
```

<div class="api-text" v-pre><p>Takes you to the last address tried. This will be the last URL tried from <code>location.handleLookupString</code>.</p></div>

</div>

<div class="api-entry">

### goToLocalSandbox {#goToLocalSandbox}

```js
location.goToLocalSandbox(path?, trigger?)
```

<div class="api-text" v-pre><p>Takes you to the local Sandbox server that's running on the same PC as Darkride.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Default</th><th>Description</th></tr></thead><tbody>
<tr><td><code>path</code> <em>optional</em></td><td>string</td><td><code>&quot;&quot;</code></td><td><p>The position and orientation to go to (e.g., <code>"/0,0,0"</code>).</p></td></tr>
<tr><td><code>trigger</code> <em>optional</em></td><td><a href="#LookupTrigger">location.LookupTrigger</a></td><td><code>StartupFromSettings</code></td><td><p>The reason for the function call. Helps ensure that user's location history is correctly maintained.</p></td></tr>
</tbody></table></div>

</div>

<div class="api-entry">

### goToUser {#goToUser}

```js
location.goToUser(username, matchOrientation?)
```

<div class="api-text" v-pre><p>Takes you to the specified user's location.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Default</th><th>Description</th></tr></thead><tbody>
<tr><td><code>username</code></td><td>string</td><td></td><td><p>The user's username.</p></td></tr>
<tr><td><code>matchOrientation</code> <em>optional</em></td><td>boolean</td><td><code>true</code></td><td><p>If <code>true</code> then go to a location just in front of the user and turn to face them, otherwise go to the user's exact location and orientation.</p></td></tr>
</tbody></table></div>

</div>

<div class="api-entry">

### handleLookupString {#handleLookupString}

```js
location.handleLookupString(address, fromSuggestions?)
```

<div class="api-text" v-pre><p>Takes you to a specified metaverse address.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Default</th><th>Description</th></tr></thead><tbody>
<tr><td><code>address</code></td><td>string</td><td></td><td><p>The address to go to: a <code>"hifi://"</code> address, an IP address (e.g., <code>"127.0.0.1"</code> or <code>"localhost"</code>), a world name, a named path on a world (starts with <code>"/"</code>), a position or position and orientation, or a user (<code>"hifi://@"</code> and the username, e.g., <code>"hifi://@name"</code>).</p></td></tr>
<tr><td><code>fromSuggestions</code> <em>optional</em></td><td>boolean</td><td><code>false</code></td><td><p>Set to <code>true</code> if the address is obtained from the "Goto" dialog. Helps ensure that user's location history is correctly maintained.</p></td></tr>
</tbody></table></div>
<div class="api-returns" v-pre><strong>Returns:</strong> boolean </div>

</div>

<div class="api-entry">

### reconnect {#reconnect}

```js
location.reconnect()
```

<div class="api-text" v-pre><p>Reconnect to the current world, the same as leaving the world and returning.</p></div>

</div>

<div class="api-entry">

### storeCurrentAddress {#storeCurrentAddress}

```js
location.storeCurrentAddress()
```

<div class="api-text" v-pre><p>Updates your current metaverse location in Darkride's <a href="Settings"><code>Settings</code></a> file as your last-known address. This can be used to ensure that you start up at that address if you exit Darkride without a later address automatically being saved.</p></div>

</div>

## Signals {#signals}

Connect a function to a signal to run it each time the signal fires; disconnect it the same way with `disconnect`.

<div class="api-entry">

### goBackPossible {#goBackPossible}

```js
location.goBackPossible.connect(function (isPossible) {
    ...
});
```

<div class="api-text" v-pre><p>Triggered when there's a change in whether or not there's a previous location that can be navigated to using <a href="#goBack">goBack</a>. (Reflects changes in the state of the "Goto" dialog's back arrow.)</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>isPossible</code></td><td>boolean</td><td><p><code>true</code> if there's a previous location to navigate to, otherwise <code>false</code>.</p></td></tr>
</tbody></table></div>

<div class="api-example" v-pre><strong>Example:</strong> <p>Report when ability to navigate back changes.</p></div>

```js
function onGoBackPossible(isPossible) {
    print("Go back possible: " + isPossible);
}

location.goBackPossible.connect(onGoBackPossible);
```

</div>

<div class="api-entry">

### goForwardPossible {#goForwardPossible}

```js
location.goForwardPossible.connect(function (isPossible) {
    ...
});
```

<div class="api-text" v-pre><p>Triggered when there's a change in whether or not there's a forward location that can be navigated to using <a href="#goForward">goForward</a>. (Reflects changes in the state of the "Goto" dialog's forward arrow.)</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>isPossible</code></td><td>boolean</td><td><p><code>true</code> if there's a forward location to navigate to, otherwise <code>false</code>.</p></td></tr>
</tbody></table></div>

<div class="api-example" v-pre><strong>Example:</strong> <p>Report when ability to navigate forward changes.</p></div>

```js
function onGoForwardPossible(isPossible) {
    print("Go forward possible: " + isPossible);
}

location.goForwardPossible.connect(onGoForwardPossible);
```

</div>

<div class="api-entry">

### hostChanged {#hostChanged}

```js
location.hostChanged.connect(function (hostname) {
    ...
});
```

<div class="api-text" v-pre><p>Triggered when you navigate to a new world.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>hostname</code></td><td>string</td><td><p>The new world's host name.</p></td></tr>
</tbody></table></div>

<div class="api-example" v-pre><strong>Example:</strong> <p>Report when you navigate to a new world.</p></div>

```js
function onHostChanged(host) {
    print("Host changed to: " + host);
}

location.hostChanged.connect(onHostChanged);
```

</div>

<div class="api-entry">

### locationChangeRequired {#locationChangeRequired}

```js
location.locationChangeRequired.connect(function (position, hasOrientationChange, orientation, shouldFaceLocation) {
    ...
});
```

<div class="api-text" v-pre><p>Triggered when an attempt is made to send your avatar to a specified position on the current world. For example, when you change worlds or enter a position to go to in the "Goto" dialog.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>position</code></td><td><a href="Vec3">Vec3</a></td><td><p>The position to go to.</p></td></tr>
<tr><td><code>hasOrientationChange</code></td><td>boolean</td><td><p>If <code>true</code> then a new <code>orientation</code> has been requested.</p></td></tr>
<tr><td><code>orientation</code></td><td><a href="Quat">Quat</a></td><td><p>The orientation to change to. Is <a href="Quat">Quat.IDENTITY</a> if <code>hasOrientationChange</code> is <code>false</code>.</p></td></tr>
<tr><td><code>shouldFaceLocation</code></td><td>boolean</td><td><p>If <code>true</code> then the request is to go to a position near that specified and orient your avatar to face it. For example when you visit someone from the "People" dialog.</p></td></tr>
</tbody></table></div>

<div class="api-example" v-pre><strong>Example:</strong> <p>Report location change requests.</p></div>

```js
function onLocationChangeRequired(newPosition, hasOrientationChange, newOrientation, shouldFaceLocation) {
    print("Location change required:");
    print("- New position = " + JSON.stringify(newPosition));
    print("- Has orientation change = " + hasOrientationChange);
    print("- New orientation = " + JSON.stringify(newOrientation));
    print("- Should face location = " + shouldFaceLocation);
}

location.locationChangeRequired.connect(onLocationChangeRequired);
```

</div>

<div class="api-entry">

### lookupResultIsNotFound {#lookupResultIsNotFound}

```js
location.lookupResultIsNotFound.connect(function (name, isUser) {
    ...
});
```

<div class="api-text" v-pre><p>Triggered when looking up the details of a metaverse user or location to go to has completed and the world or user could not be found.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>name</code></td><td>string</td><td><p>The place's or user's name that was looked up, or <code>""</code> for a world ID.</p></td></tr>
<tr><td><code>isUser</code></td><td>boolean</td><td><p><code>true</code> if a user was looked up, <code>false</code> if a place or world.</p></td></tr>
</tbody></table></div>

</div>

<div class="api-entry">

### lookupResultIsOffline {#lookupResultIsOffline}

```js
location.lookupResultIsOffline.connect(function (name, isUser) {
    ...
});
```

<div class="api-text" v-pre><p>Triggered when looking up the details of a metaverse user or location to go to has completed and the world or user is offline.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>name</code></td><td>string</td><td><p>The place's or user's name that was looked up, or <code>""</code> for a world ID.</p></td></tr>
<tr><td><code>isUser</code></td><td>boolean</td><td><p><code>true</code> if a user was looked up, <code>false</code> if a place or world.</p></td></tr>
</tbody></table></div>

</div>

<div class="api-entry">

### lookupResultIsRefused {#lookupResultIsRefused}

```js
location.lookupResultIsRefused.connect(function (name, isUser) {
    ...
});
```

<div class="api-text" v-pre><p>Triggered when looking up the details of a metaverse user or location to go to has completed and the metaverse refused it because the sign-in has ended (an answer of 401): the place may well exist.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>name</code></td><td>string</td><td><p>The place's or user's name that was looked up, or <code>""</code> for a world ID.</p></td></tr>
<tr><td><code>isUser</code></td><td>boolean</td><td><p><code>true</code> if a user was looked up, <code>false</code> if a place or world.</p></td></tr>
</tbody></table></div>

</div>

<div class="api-entry">

### lookupResultsFinished {#lookupResultsFinished}

```js
location.lookupResultsFinished.connect(function () {
    ...
});
```

<div class="api-text" v-pre><p>Triggered when looking up the details of a metaverse user or location to go to has completed (successfully or unsuccessfully).</p></div>

</div>

<div class="api-entry">

### pathChangeRequired {#pathChangeRequired}

```js
location.pathChangeRequired.connect(function (path) {
    ...
});
```

<div class="api-text" v-pre><p>Triggered when an attempt is made to send your avatar to a new named path on the world (set in the world server's settings). For example, when you enter a "/" followed by the path's name in the "GOTO" dialog.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>path</code></td><td>string</td><td><p>The name of the path to go to.</p></td></tr>
</tbody></table></div>

<div class="api-example" v-pre><strong>Example:</strong> <p>Report path change requests.</p></div>

```js
function onPathChangeRequired(newPath) {
    print("onPathChangeRequired: newPath = " + newPath);
}

location.pathChangeRequired.connect(onPathChangeRequired);
```

</div>

<div class="api-entry">

### possibleDomainChangeRequired {#possibleDomainChangeRequired}

```js
location.possibleDomainChangeRequired.connect(function (domainURL, domainID) {
    ...
});
```

<div class="api-text" v-pre><p>Triggered when a request is made to go to an IP address.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>domainURL</code></td><td>Url</td><td><p>URL for world</p></td></tr>
<tr><td><code>domainID</code></td><td><a href="Uuid">Uuid</a></td><td><p>The UUID of the world to go to.</p></td></tr>
</tbody></table></div>

</div>

<div class="api-entry">

### possibleDomainChangeRequiredViaICEForID {#possibleDomainChangeRequiredViaICEForID}

```js
location.possibleDomainChangeRequiredViaICEForID.connect(function (iceServerHostName, domainID) {
    ...
});
```

<div class="api-text" v-pre><p>Triggered when a request is made to go to a named world or user.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>iceServerHostName</code></td><td>string</td><td><p>IP address of the ICE server.</p></td></tr>
<tr><td><code>domainID</code></td><td><a href="Uuid">Uuid</a></td><td><p>The UUID of the world to go to.</p></td></tr>
</tbody></table></div>

</div>

## Types {#types}

<div class="api-entry">

### LookupTrigger {#LookupTrigger}

<div class="api-text" v-pre><p>The reasons for an address lookup via the metaverse API are defined by numeric values:</p>
 <table> <thead> <tr> <th>Name</th> <th>Value</th> <th>Description</th> </tr>
 </thead>
 <tbody> <tr> <td><strong>UserInput</strong></td> <td><code>0</code></td> <td>User-typed input.</td> </tr>
 <tr> <td><strong>Back</strong></td> <td><code>1</code></td> <td>Address from a <a href="#goBack">goBack</a> call.</td> </tr>
 <tr> <td><strong>Forward</strong></td> <td><code>2</code></td> <td>Address from a <a href="#goForward">goForward</a> call.</td> </tr>
 <tr> <td><strong>StartupFromSettings</strong></td> <td><code>3</code></td> <td>Initial location at Darkride start-up from settings.</td> </tr>
 <tr> <td><strong>DomainPathResponse</strong></td> <td><code>4</code></td> <td>A named path in the world.</td> </tr>
 <tr> <td><strong>Internal</strong></td> <td><code>5</code></td> <td>An internal attempt to resolve an alternative path.</td> </tr>
 <tr> <td><strong>AttemptedRefresh</strong></td> <td><code>6</code></td> <td>A refresh after connecting to a world.</td> </tr>
 <tr> <td><strong>Suggestions</strong></td> <td><code>7</code></td> <td>Address from the Goto dialog.</td> </tr>
 <tr> <td><strong>VisitUserFromPAL</strong></td> <td><code>8</code></td> <td>User from the People dialog.</td> </tr>
 </tbody>
 </table></div>
<div class="api-type" v-pre><strong>Type:</strong> number</div>

</div>

## Deprecated {#deprecated}

Still there for older scripts; new scripts should not use these.

<div class="api-entry">

### goToViewpointForPath {#goToViewpointForPath}

```js
location.goToViewpointForPath(path, namedPath)
```

::: warning Deprecated
<div class="api-text" v-pre><p>This function is deprecated and will be removed.</p></div>
:::

<div class="api-text" v-pre><p>Takes you to a position and orientation resulting from a lookup for a named path in the world (set in the world server's settings).</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>path</code></td><td>string</td><td><p>The position and orientation corresponding to the named path.</p></td></tr>
<tr><td><code>namedPath</code></td><td>string</td><td><p>The named path that was looked up on the server.</p></td></tr>
</tbody></table></div>
<div class="api-returns" v-pre><strong>Returns:</strong> boolean </div>

</div>

<div class="api-entry">

### lookupShareableNameForDomainID {#lookupShareableNameForDomainID}

```js
location.lookupShareableNameForDomainID(domainID)
```

::: warning Deprecated
<div class="api-text" v-pre><p>This function is deprecated and will be removed.</p></div>
:::

<div class="api-text" v-pre><p>Retrieves and remembers the place name for the given world ID if the place name is not already known.</p></div>
<div class="api-table" v-pre><strong>Parameters</strong><table><thead><tr><th>Name</th><th>Type</th><th>Description</th></tr></thead><tbody>
<tr><td><code>domainID</code></td><td><a href="Uuid">Uuid</a></td><td><p>The UUID of the world.</p></td></tr>
</tbody></table></div>

</div>

<div class="api-entry">

### refreshPreviousLookup {#refreshPreviousLookup}

```js
location.refreshPreviousLookup()
```

::: warning Deprecated
<div class="api-text" v-pre><p>This function is deprecated and will be removed.</p></div>
:::

<div class="api-text" v-pre><p>Refreshes the current address, e.g., after connecting to a world in order to position the user to the desired location.</p></div>

</div>

::: tip Names from the engine's history
Names and addresses with `hifi` or `tivoli` in them, such as `hifi_pbr`, a `hifi://` address or an example file's address, come from the engine's history and still work. Type them as they are.
:::
