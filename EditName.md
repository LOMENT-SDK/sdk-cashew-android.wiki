## Edit Name

Call this method if you want to edit the name of the user on the server. This is accomplished by calling the UserManager().editName() and passing in valid email and name:

<pre>
new UserManager().editName(
      context,
      email,
      name,
      this);
</pre>

The edit name results are handled in the following callbacks:

<pre>
@Override
public void onEditNameSuccess(final Context context, Bundle bundle) {
	//Handle Edit Name Success
}

@Override

public void onError(final Context context, CNError error, Bundle bundle) {
	//Handle Edit Name Error
}
</pre>
