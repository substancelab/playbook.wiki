We use https://github.com/thoughtbot/administrate as the admin-UI for most our apps. This is a collection of common customisation we've made.

## Add a default sort order to dashboard

You want to order resources on the dashboard index by some field by default, yet leave it up to the user to change the sort order by clicking column headers.

```
module Admin
  class SomeController < Admin::ApplicationController
    private

    def default_order
      Administrate::Order.new(:created_at, :desc)
    end

    def order
      @_order ||= if params[:order] && params[:direction]
        order_from_params
      else
        default_order
      end
    end

    def order_from_params
      Administrate::Order.new(params[:order], params[:direction])
    end
  end
end
```

