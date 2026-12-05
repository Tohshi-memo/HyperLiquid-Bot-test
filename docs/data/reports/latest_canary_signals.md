# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-05T20:22:27.676196+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.0679` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `3.0624` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `2.2654` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- polymarket_volume_spike: score `2.24` - Polymarket crypto volume is unusually high.

## Class Returns

- 15m: commodity avg `-0.0018` n `13`; crypto_alt avg `0.0644` n `240`; crypto_major avg `-0.2636` n `8`; equity avg `0.016` n `169`; fx avg `-0.0008` n `6`; index avg `0.0078` n `27`; metal avg `-0.004` n `21`; unknown avg `0.8506` n `1259`
- 1h: commodity avg `-0.0133` n `13`; crypto_alt avg `0.6565` n `240`; crypto_major avg `0.6236` n `8`; equity avg `0.07` n `169`; fx avg `-0.0027` n `6`; index avg `-0.0059` n `27`; metal avg `0.0038` n `21`; unknown avg `8.239` n `1235`
- 4h: commodity avg `0.014` n `13`; crypto_alt avg `3.4158` n `240`; crypto_major avg `3.0764` n `8`; equity avg `0.811` n `169`; fx avg `-0.0061` n `6`; index avg `0.0722` n `27`; metal avg `0.0085` n `21`; unknown avg `66.8587` n `1189`
- 24h: commodity avg `-0.0955` n `13`; crypto_alt avg `-7.9976` n `240`; crypto_major avg `-8.6352` n `8`; equity avg `-0.9051` n `169`; fx avg `-0.0137` n `6`; index avg `-0.0889` n `27`; metal avg `-0.073` n `21`; unknown avg `243.6358` n `1020`

## Correlations

- market_context_score -> metal_forward_1h_return_pct: corr `-0.1018`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1003`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0983`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0944`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0809`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0761`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.0733`, n `668`, weak_sample_signal
- polymarket_volume_24h -> equity_forward_1h_return_pct: corr `-0.0699`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `-0.0666`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.0593`, n `668`, weak_sample_signal
