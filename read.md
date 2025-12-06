import org.kohsuke.github.GitHub;
import org.kohsuke.github.GHRepository;

public class CreateN8nRepo {
    public static void main(String[] args) throws Exception {
        String token = "ghp_YOUR_TOKEN_HERE";  // Paste from Step 1
        GitHub github = GitHub.connectUsingOAuth(token);
        
        GHRepository repo = github.createRepository("n8n-workflows")
            .description("n8n automation workflows")
            .privateRepo(false)
            .autoInit(true)
            .create();
        System.out.println("Repo created: " + repo.getHtmlUrl());
    }
}
