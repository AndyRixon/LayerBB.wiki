For any help, you can visit our forum [here](https://www.layerbb.com).

Themes folders are located in `/public/themes`.

For every theme, there are 5 **required** entity in the JSON file.
* buttons
* entities
* templates: forum
* templates: members
* templates: page

**buttons**

This entity file contains buttons used throughout the forum.

**entities**

This entity file contains important markups that is used throughout the forum.

**forum**

This template contains the structure for the `forum homepage` in the software.

**members**

This template contains the structure for `members page` in the software.

**page**

This template contains the structure for all other pages in the software.

# Checking if Facebook Authentication is enabled.
Available in `forum`, `members`, `page`.
**LayerBB 1.0.0 and newer.**
```html
@if ($LAYER->data['facebook_authenticate'] == "1")
<a href="%facebook_login_url%" class="btn btn-info btn-sm"><i class="fa fa-facebook"></i> Sign In with Facebook</a>
@endif
```
# Check if user is logged in.
Available in `forum`, `members`, `page`.
**LayerBB 1.0.0 and newer.**
```html
@if ($LAYER->sess->isLogged)
Contents here for users who are logged in.
@else
Contents here for users who are not logged in.
@endif
```
# User Navigation
User have to be logged in or it will return an error.
Available in `forum`, `members`, `page`.
**LayerBB 1.0.0 and newer.**
```html
<ul class="dropdown-menu" role="menu">
  @foreach ($LAYER->user->userLinks() as $name => $link)
    <li>
      <a href="{{ $link }}">
        {{ $name }}
      </a>
    </li>
    @endforeach
</ul>
```
# Private Mesages
User have to be logged in or it will return an error.
Available in `forum`, `members`, `page`.
**LayerBB 1.0.0 and newer.**
```html
<ul class="dropdown-menu dropdown-messages" role="menu">
  @if (count($LAYER->user->userMessages()) > 0)
    @foreach ($LAYER->user->userMessages() as $msg)
    <li>
      <a href="{{ $msg['view_url'] }}">
        <h4>
          {{ $msg['message_title'] }}
          <br />
          <small>By {{ $msg['message_sender'] }} at
          {{ date('F j, Y', $msg['message_time']) }}</small>
        </h4>
      </a>
    </li>
    @endforeach
  @else
    <li role="presentation" class="dropdown-header">No Messages</li>
  @endif
  <li><a href="%site_url%/conversations.php/cmd/new">New Message</a></li>
</ul>
```
# Private Mesages
User have to be logged in or it will return an error.
Available in `forum`, `members`, `page`.
**LayerBB 1.0.0and newer.**
```html
<li class="dropdown">
  <a href="#" class="dropdown-toggle" data-toggle="dropdown" style="overflow:auto;">
    <i class="fa fa-bell"></i>
    @if (count($LAYER->user->notifications()) > 0)
    <span class="badge">
      {{ count($LAYER->user->notifications()) }}
    </span>
    @endif
  </a>
  <ul class="dropdown-menu">
    @if (count($LAYER->user->notifications()) < 1)
    <li role="presentation" class="disabled"><a role="menuitem" tabindex="-1" href="#">No new notifications yet.</a></li>
    @else
    @foreach ($LAYER->user->notifications() as $note)
    <li><a href="{{ $note['notice_link'] }}">
      {{ $note['notice_content'] }}
      <small class="text-muted">{{ date('F j, Y', $note['time_received']) }}</small>
    </a>
  </li>
  @endforeach
  {{ $LAYER->user->clearNotification() }}
  @endif
  </ul>
</li>
```