## Authentication System

For the authentication system, we utilize the [Django-Rest-Knox](https://james1345.github.io/django-rest-knox/) library which works in tandem with the Django Rest Framework (DRF) library. Knox tokens allow a single user to be logged in on multiple devices, as it issues JWTs on a per client basis, whereas DRF tokens allow only a single token per user. Additionally, Knox tokens are stored in the database in an encrypted format, mitigating vulnerability issues that DRF tokens present. Authentication has been configured in accounts directory for the API and on the App.js file for the client directory.

## Backend Implementation

#### Installation & Setup

Knox must be installed as an additional dependency and included as an installed app in the `api/settings.py` file as "knox". It is also specified as a REST_FRAMEWORK object as such:

```Python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': ('knox.auth.TokenAuthentication',)
}
```
Knox tokens' expiration can be configured, but as of now, we utilize the default configuration (10 hours).

#### URLs

Knox views are imported in the `accounts/urls.py` file. We follow the knox url pattern suggestions with 'auth' as the primary resource for any JWT related requests. The following patterns have thus far been included:

```Python
    path('auth', include('knox.urls')),
    path('auth/register', RegisterAPI.as_view()),
    path('auth/login', LoginAPI.as_view()),
    path('auth/user', UserAPI.as_view()),
    path('auth/logout', knox_views.LogoutView.as_view(), name='knox_logout'),
```

Note that the primary resource **must** include `'knox.urls'` to register it as the authentication path. Knox also includes a default view that has built in logout functionality. This `LogoutView` only accepts a POST request with an empty body, effectively removing the web token.

#### Views

