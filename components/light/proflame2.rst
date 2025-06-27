Proflame 2 Flame and Light
===========

.. seo::
    :description: Instructions for setting up the flame and light on a Proflame 2 controlled fireplace.
    :image: brightness-medium.svg

The ``proflame2`` light platform creates a simple brightness-only control for the flame and light feature of a SIT Proflame 2 controlled fireplace.

Which particular light on the fireplace can be controlled differs by manufacturer and model.
On the IFC this light is referred to as "Lamp" and is connected to the X11 connector.
Often this will be the light that illuminates the firebox from the top.
Napoleon, for example, calls this feature the "Night Light".

This requires the :doc:`/components/proflame2` component to be set up before you can use this platform.

Configuration variables:
------------------------

- **flame** (*Optional*, :ref:`Light <config-light>`): Light configuration for the flame.
  All options from :ref:`Light <config-light>`.
- **light** (*Optional*, :ref:`Light <config-light>`): Light configuration for the light.
  All options from :ref:`Light <config-light>`.

.. note::

    It is recommended to leave the ``gamma_correct`` setting at the default value for this component of ``1.0``.
    If set to a different value the brightness setting will behave non-linearly, which may lead to unexpected results given the limited 6 step scale of the IFC.

    The flame also has a ``default_transition_length`` setting of ``0s``. The valve controlling the burners inherently has a delay
    when changing the flame height and setting a transition length may lead to unexpected behaviour.

See Also
--------

- :doc:`/components/proflame2`
- :doc:`/components/light/index`
- :apiref:`proflame2/light/proflame2_lights.h`
- :ghedit:`Edit`
