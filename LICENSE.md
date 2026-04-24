const authSearch = await addIntegration("blueprint:javascript_log_in_with_replit");
console.log("Auth Add:", JSON.stringify(authSearch, null, 2));
const pgSearch = await addIntegration("blueprint:javascript_database");
console.log("PG Add:", JSON.stringify(pgSearch, null, 2));
