The complete list of gems in Azure Ruby SDK could be found [here](https://github.com/Azure/azure-sdk-for-ruby/wiki/Azure-SDK-gems). Each gem, in the list, could be installed directly such as:

```bash
gem install azure_mgmt_compute
gem install azure_mgmt_storage
gem install azure_mgmt_resources
gem install azure_mgmt_network
```

Or use them in your Gemfile.

```Ruby
gem 'azure_mgmt_storage'
gem 'azure_mgmt_compute'
gem 'azure_mgmt_resources'
gem 'azure_mgmt_network'
```

Alternatively, you could use `gem install azure_sdk` or `gem 'azure'`(in your gemfile) to install all the associated azure gems. 