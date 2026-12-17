# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-17T17:37:52.266257+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.2695` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `2.1315` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.1624` n `13`; crypto_alt avg `-0.0447` n `240`; crypto_major avg `-0.0247` n `8`; equity avg `0.0971` n `170`; fx avg `-0.0047` n `6`; index avg `0.0331` n `27`; metal avg `0.0537` n `21`; unknown avg `0.3239` n `1280`
- 1h: commodity avg `-0.1254` n `13`; crypto_alt avg `1.1114` n `240`; crypto_major avg `1.244` n `8`; equity avg `0.1351` n `170`; fx avg `-0.0214` n `6`; index avg `0.0571` n `27`; metal avg `0.1768` n `21`; unknown avg `0.4395` n `1256`
- 4h: commodity avg `-0.0922` n `13`; crypto_alt avg `2.0546` n `240`; crypto_major avg `2.1773` n `8`; equity avg `2.4164` n `170`; fx avg `-0.0187` n `6`; index avg `0.3242` n `27`; metal avg `0.0458` n `21`; unknown avg `0.2415` n `1242`
- 24h: commodity avg `0.2973` n `13`; crypto_alt avg `7.6101` n `240`; crypto_major avg `7.9306` n `8`; equity avg `6.8412` n `170`; fx avg `-0.1433` n `6`; index avg `0.6479` n `27`; metal avg `1.0478` n `21`; unknown avg `8.0681` n `1096`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1824`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1764`, n `668`, weak_sample_signal
- flow_alert_score -> index_forward_1h_return_pct: corr `0.1731`, n `668`, weak_sample_signal
- flow_alert_score -> equity_forward_1h_return_pct: corr `0.1676`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.1591`, n `668`, weak_sample_signal
- polymarket_volume_24h -> unknown_forward_1h_return_pct: corr `0.1508`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0656`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `-0.0614`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `0.0569`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0566`, n `668`, weak_sample_signal
