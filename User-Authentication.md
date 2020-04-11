# Authentication System

For the authentication system, we utilize the [Django-Rest-Knox](https://james1345.github.io/django-rest-knox/) library which works in tandem with the Django Rest Framework (DRF) library. Knox tokens allow a single user to be logged in on multiple devices, as it issues JWTs on a per client basis, whereas DRF tokens allow only a single token per user. Additionally, Knox tokens are stored in the database in an encrypted format, mitigating vulnerability issues that DRF tokens present. Authentication has been configured in accounts directory for the API and on the App.js file and services directory on the client side.

## Backend Implementation

### Installation & Setup

Knox must be installed as an additional dependency and included as an installed app in the `api/settings.py` file as "knox". It is also specified as a REST_FRAMEWORK object as such:

```Python
REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': ('knox.auth.TokenAuthentication',)
}
```
Knox tokens' expiration can be configured, but as of now, we utilize the default configuration (10 hours).

### URLs

Knox views are imported in the `accounts/urls.py` file. We follow the knox url pattern suggestions with 'auth' as the primary resource for any JWT related requests. The following patterns have thus far been included:

```Python
    path('auth', include('knox.urls')),
    path('auth/register', RegisterAPI.as_view()),
    path('auth/login', LoginAPI.as_view()),
    path('auth/user', UserAPI.as_view()),
    path('auth/logout', knox_views.LogoutView.as_view(), name='knox_logout'),
```

Note that the primary resource **must** include `'knox.urls'` to register it as the authentication path. Knox also includes a default view that has built in logout functionality. This `LogoutView` only accepts a POST request with an empty body, effectively removing the web token.

### Views

3 custom views have been implemented for the authentication process. The RegisterAPI and LoginAPI views both submit post requests and return a response with the user information as well as the web token imported from the Knox model `AuthToken`. Every new user that registers and anytime an existing user logs in, they will receive a new knox token. The primary difference between these 2 views is that the RegisterAPI view saves a new user to the database and also accepts user profile data:

```Python

class RegisterAPI(generics.GenericAPIView):
    serializer_class = RegisterSerializer

    def post(self, request, *args, **kwargs):
        # create a mutable copy of the request data in order to perform .pop('profile')
        mutable_request_data = request.data.copy()
        profile_data = {}
        if 'profile' in mutable_request_data:
            profile_data = mutable_request_data.pop('profile')

        serializer = self.get_serializer(data=mutable_request_data)
        serializer.is_valid(raise_exception=True)
        user = serializer.save()
        profile = Profile.objects.create(user=user, **profile_data)

        return Response({
            "user": UserSerializer(user, context=self.get_serializer_context()).data,
            "token": AuthToken.objects.create(user)[1]
        })
```

The third view is for viewing an authenticated user: UserAPI. It returns a user object, but is only viewable if that user has been authenticated.

### Serializers

The custom serializers have been implemented for the same three views. The UserSerializer includes pertinent user information as well as the corresponding profile information for that user. The LoginSerializer corresponds to the LoginAPI view and it validates credentials by utilizing the Django Authentication `authenticate()` method, taking the user input data as an argument. Finally, the RegisterSerializer includes a create method which calls on the create_user method from the CustomerUser class in the `managers.py` file:

```Python
class CustomUserManager(BaseUserManager):
    def create_user(self, email, password, **extra_fields):
        """
        Create and save a User with the given email and password.
        """
        if not email:
            raise ValueError(('The Email must be set'))
        email = self.normalize_email(email)
        user = self.model(email=email, **extra_fields)
        user.set_password(password)
        user.save()
        return user

    def create_superuser(self, email, password, **extra_fields):
        """
        Create and save a SuperUser with the given email and password.
        """
        extra_fields.setdefault('is_staff', True)
        extra_fields.setdefault('is_superuser', True)
        extra_fields.setdefault('is_active', True)

        if extra_fields.get('is_staff') is not True:
            raise ValueError(('Superuser must have is_staff=True.'))
        if extra_fields.get('is_superuser') is not True:
            raise ValueError(('Superuser must have is_superuser=True.'))
        return self.create_user(email, password, **extra_fields)
```

This Manager borrows from Django's BaseUserManager class and is instantiated in the actual CustomUser model as defined in the `models.py` file. At this time, only the standard create_user method has been implemented and there is not currently a way to create superusers through this API. We hope to implement this further down the way so that admins may utilize the site.

## Frontend Implementation

### Monitor Login Status

Users can sign up, login and logout in the application, however, there is limited implementation of profile data associated with user at this time. These functions have been implemented in the `services/User.js` file in the client directory. At this time, we have utilized the Javascript `fetch()` API to make AJAX calls for authentication purposes.

Whether or not a user is 'logged in' is determined by a state property in the `App.js` file, so that this property can be accessed across the entirety of the application:

```Javascript

this.state = {
      logged_in:
        localStorage.getItem("token") && localStorage.getItem("token") != undefined ? true : false,
      email: "",
      first_name: "",
      image: ""
    };

```

The client checks to see if the user is logged in after the application initially renders (`ComponentDidMount()`), and if they are (i.e. from a previous session), an AJAX request is sent to API with the current session's token as the header, to retrieve the user's information. If the token is still valid, the user information will be returned, otherwise (e.g. if the token expires), the user will be logged out. We hope to implement token refresh requests down the line.

### Storing Tokens

Currently, JWTs are stored in localStorage. This is not a long term solution, due to the vulnerability of XSS attacks. We hope to implement JWT storage with a more secure API (e.g. httpOnlyCookie) in memory down the line. More info [here](https://hasura.io/blog/best-practices-of-using-jwt-with-graphql/#jwt_security).

### Registration

The frontend implementation of registration occurs in the onboarding page. Once a user goes through the necessary steps (only the first page is mandatory) and submits register on the third page