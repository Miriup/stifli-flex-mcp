# Polylang Tools Migration Guide

## Overview

Version 1.0.5 adds 7 new Polylang language support tools to the MCP server. This guide explains how to enable these tools on existing installations.

## New Tools Added

### Language Management
- `pll_get_languages` - List all configured Polylang languages

### Post Language Operations
- `pll_set_post_language` - Assign language to a post
- `pll_get_post_translations` - Get translation mappings for a post
- `pll_link_post_translations` - Link multiple posts as translations

### Term Language Operations
- `pll_set_term_language` - Assign language to a taxonomy term
- `pll_get_term_translations` - Get translation mappings for a term
- `pll_link_term_translations` - Link multiple terms as translations

## Automatic Migration

The migration happens automatically when you upgrade to version 1.0.5:

1. **Deactivate** the StifLi Flex MCP plugin in WordPress
2. **Update** to version 1.0.5
3. **Reactivate** the plugin

Upon reactivation, the following migrations will run automatically:

- `stifli_flex_mcp_maybe_add_polylang_tools()` - Adds the 7 Polylang tools to the tools table
- `stifli_flex_mcp_maybe_add_polylang_to_system_profiles()` - Updates system profiles with Polylang tools

### Which Profiles Get Updated?

**Read-only Polylang tools** are added to:
- WordPress Read Only
- Safe Mode
- WooCommerce Read Only

**All Polylang tools** are added to:
- WordPress Full Management
- Complete Site

## Manual Verification

After upgrading, verify the tools are available:

### Via WordPress Admin

1. Go to **Settings → StifLi Flex MCP → Tools**
2. Scroll to find the new categories:
   - "Polylang - Languages"
   - "Polylang - Translations"
3. Ensure all 7 tools are listed and enabled

### Via MCP Protocol

Test with a `tools/list` request:

```bash
curl -X POST 'https://your-site.com/wp-json/stifli-flex-mcp/v1/messages' \
  -H 'Content-Type: application/json' \
  -u 'username:application_password' \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

Look for tools starting with `pll_` in the response.

## Troubleshooting

### Tools Not Showing Up

If the Polylang tools don't appear after reactivation:

1. **Check database** - Verify tools exist:
   ```sql
   SELECT tool_name, category, enabled
   FROM wp_sflmcp_tools
   WHERE tool_name LIKE 'pll_%';
   ```

2. **Manually trigger migration**:
   - Deactivate the plugin
   - Delete the plugin (don't worry, settings are preserved)
   - Reinstall version 1.0.5
   - Activate the plugin

3. **Check Polylang installation** - The tools require Polylang to be installed and active to function properly (though they'll still appear in the tool list)

### Tools Are Disabled

If tools appear but are disabled:

1. Go to **Settings → StifLi Flex MCP → Tools**
2. Find the Polylang categories
3. Enable the desired tools manually
4. Click **Save Changes**

### Profile Not Updated

If your custom profile doesn't have the new tools:

1. Go to **Settings → StifLi Flex MCP → Profiles**
2. Edit your profile
3. Enable the Polylang tools you need
4. Save the profile

Or create a new profile based on "WordPress Full Management" which includes all Polylang tools.

## Usage Examples

### Get Available Languages

```json
{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "tools/call",
  "params": {
    "name": "pll_get_languages",
    "arguments": {}
  }
}
```

### Set Post Language

```json
{
  "jsonrpc": "2.0",
  "id": 2,
  "method": "tools/call",
  "params": {
    "name": "pll_set_post_language",
    "arguments": {
      "post_id": 123,
      "language": "de"
    }
  }
}
```

### Link Post Translations

```json
{
  "jsonrpc": "2.0",
  "id": 3,
  "method": "tools/call",
  "params": {
    "name": "pll_link_post_translations",
    "arguments": {
      "translations": {
        "en": 100,
        "de": 123,
        "es": 456
      }
    }
  }
}
```

## Technical Details

### Database Changes

The migration adds 7 rows to the `wp_sflmcp_tools` table and updates the `wp_sflmcp_profile_tools` table to link Polylang tools with system profiles.

### Migration Safety

- Migrations are **idempotent** - safe to run multiple times
- They check if tools already exist before inserting
- They preserve any custom profile configurations
- No data is deleted during migration

### Rollback

If you need to remove the Polylang tools:

```sql
DELETE FROM wp_sflmcp_tools WHERE tool_name LIKE 'pll_%';
DELETE FROM wp_sflmcp_profile_tools WHERE tool_name LIKE 'pll_%';
```

Then deactivate and reactivate the plugin to refresh the tool list.

## Support

For issues or questions:
- Report bugs at: https://github.com/Miriup/stifli-flex-mcp/issues
- Check documentation at: https://github.com/Miriup/stifli-flex-mcp
