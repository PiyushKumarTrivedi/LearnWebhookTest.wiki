Welcome to the LearnWebhookTest wiki!
Learning on the way!!
Testing
complete the understanding of webhook
wth secret key


module.exports = async function (context, req) {
    context.log('JavaScript HTTP trigger function processed a request.');
    var hmac = Crypto.createHmac("sha1", "key=");
    var signature = hmac.update(JSON.stringify(req.body)).digest('hex');
    var shaSignature = `sha1=${signature}`;
    var gitHubSignature = req.headers['x-hub-signature'];
if (!shaSignature.localeCompare(gitHubSignature)) {
  if (req.body.repository.name){
    context.res = {
        body: "Repository is: " + req.body.repository.name + ", Event Type is: " + req.headers['x-github-event']
    };
    }
    else {
        context.res = {
            status: 400,
            body: "Please pass a name on the query string or in the request body"
        };
    }
}else {
    context.res = {
        status: 401,
        body: "Signatures don't match"
    };
}
};