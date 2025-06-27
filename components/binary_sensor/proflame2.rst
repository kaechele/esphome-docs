Proflame 2 Binary Sensor
========

.. seo::
    :description: Instructions for setting up a Proflame 2 IFC binary sensor.
    :image: sit.svg

The ``proflame2`` binary sensor platform allows monitoring the control state of a Proflame 2
:abbr:`IFC (Integrated Fireplace Controller)` using the ``proflame2`` component.

The Proflame 2 fan requires a :doc:`/components/proflame2` to be configured.

If your fireplace is equipped with a comfort fan connected to X10 on your IFC, you can create the fan in your configuration as follows:

.. code-block:: yaml

    # Create a proflame2 fan
    binary_sensor:
      - platform: "proflame2"
        name: "Fireplace Control State"


Configuration variables:
------------------------

- All options from :ref:`Binary Sensor <config-binary_sensor>`.

See Also
--------

- :doc:`/components/proflame2`
- :doc:`/components/fan/index`
- :apiref:`proflame2/fan/proflame2_fan.h`
- :ghedit:`Edit`
