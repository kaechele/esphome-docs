Proflame 2 Fan
========

.. seo::
    :description: Instructions for setting up a Proflame 2 IFC fan.
    :image: sit.svg

The ``proflame2`` fan platform allows controlling the comfort fan on a Proflame 2
:abbr:`IFC (Integrated Fireplace Controller)` using the ``proflame2`` component.

The Proflame 2 fan requires a :doc:`/components/proflame2` to be configured.

If your fireplace is equipped with a comfort fan connected to X10 on your IFC, you can create the fan in your configuration as follows:

.. code-block:: yaml

    # Create a proflame2 fan
    fan:
      - platform: "proflame2"
        name: "Fireplace Fan"

The fan has six speeds that can be set. It does not support oscillation, direction control or presets.


Configuration variables:
------------------------

- All options from :ref:`Fan <config-fan>` except those pertaining to oscillation, direction control and presets.


See Also
--------

- :doc:`/components/proflame2`
- :doc:`/components/fan/index`
- :apiref:`proflame2/fan/proflame2_fan.h`
- :ghedit:`Edit`
