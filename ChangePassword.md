## Change Password

Call this method if you want to change the password of the user on the server. This is accomplished by calling the UserManager().changePassword() and passing in valid email and password :

<pre>
new UserManager().changePassword(
	context,
	email,
	password,
	this);
</pre>

The change password results are handled in the following callbacks:

<pre>
@Override
public void onSuccess(Context context, Bundle bundle) {

	//Handle Change Password Success
}

@Override

public void onError(final Context context, CNError error, Bundle bundle) {
	//Handle Change Password Error
}
</pre>
