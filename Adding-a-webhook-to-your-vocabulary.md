So you published your vocabulary as a turtle file and now want to use the webhook functionality to automatically publish it with SkoHub-Vocabs? Follow these steps using the example of the SkoHub-Vocabs Test Server of the Hochschulbibliothekszentrum NRW (e.g. https://test.skohub.io/dini-ag-kim/):

1. Go to your repository containing your vocabulary file serialized in Turtle format

2. Go to "Settings" -> "Webhooks" -> "Add Webhook"
![grafik](https://user-images.githubusercontent.com/18149685/168564092-12a858e4-c2e9-44ed-a20b-38642a82053f.png)

3. Enter `https://test.skohub.io/build` as payload URL, choose `application/json` as content type and enter the secret. (Please [contact](http://lobid.org/team/) us for the secret if you want to try it out.)

![grafik](https://user-images.githubusercontent.com/18149685/168564594-35e589ba-51ac-46ad-b7f8-0c1076a7c2f0.png)

4. In case you get a error message, don't worry. GitHub is sending a Ping to the SkoHub-Vocabs endpoint, which it does not handle. To build the vocab we need to make a commit. So go ahead and commit a change to your repository for the webhooks to be run.

5. After the commit you can go to the webhook settings again. Go to "Recend deliveries tab", choose the latest commit and click on the "Response" tab. You should see a message in the repo settings that the build was triggered.

![grafik](https://user-images.githubusercontent.com/18149685/168565360-b5b0d80d-b57a-41d2-87b0-06672685ebc6.png)

6. Going to the displayed URL you will find additional information as well as the link to your built vocabulary:

![grafik](https://user-images.githubusercontent.com/18149685/168566910-6ce4a3a0-81ec-41c7-9309-a997658f2ea2.png)


## Links

- [How to publish a SKOS scheme](https://blog.lobid.org/2019/09/27/presenting-skohub-vocabs.html#how-to-publish-a-skos-scheme-from-github-with-skohub-vocabs) published in SkoHub Blog