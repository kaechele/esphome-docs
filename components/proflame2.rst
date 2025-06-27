Proflame 2 IFC
========

.. seo::
    :description: Instructions for setting up the Proflame 2 component.
    :image: sit.svg

The ``proflame2`` component creates a serial connection to a SIT Proflame 2 Integrated Fireplace Controller for platforms to use.

.. figure:: /images/sit.svg
    :align: center
    :width: 40%

The ``proflame2`` serial component requires a :ref:`UART bus <uart>` to be configured.
Put the ``proflame2`` component in the config to allow other components to use it.

.. code-block:: yaml

    # Register the Proflame 2 connection
    proflame2:


Configuration variables:
------------------------

- **update_interval** (*Optional*, :ref:`config-time`): The interval to update the state
  from the IFC. Defaults to ``1s``.


See Also
--------

- :doc:`/components/fan/proflame2`
- :doc:`/components/light/proflame2`
- :doc:`/components/switch/proflame2`
- :doc:`/components/binary_sensor/proflame2`
- :apiref:`proflame2/proflame2.h`
- :ghedit:`Edit`
