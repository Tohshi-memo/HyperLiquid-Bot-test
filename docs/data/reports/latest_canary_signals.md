# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-03T17:22:32.856015+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `4.5146` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `4.2293` - Commodity perps and crypto are moving differently; check macro-linked stress.

## Class Returns

- 15m: commodity avg `-0.0837` n `13`; crypto_alt avg `0.2785` n `240`; crypto_major avg `0.0726` n `8`; equity avg `-0.017` n `169`; fx avg `0.0014` n `6`; index avg `-0.0132` n `27`; metal avg `0.0319` n `21`; unknown avg `0.0305` n `1259`
- 1h: commodity avg `0.037` n `13`; crypto_alt avg `-0.7243` n `240`; crypto_major avg `-0.7336` n `8`; equity avg `0.2547` n `169`; fx avg `-0.0131` n `6`; index avg `0.0152` n `27`; metal avg `-0.0602` n `21`; unknown avg `3.3747` n `1249`
- 4h: commodity avg `0.2328` n `13`; crypto_alt avg `2.4089` n `240`; crypto_major avg `4.4621` n `8`; equity avg `3.4901` n `169`; fx avg `0.0187` n `6`; index avg `0.2715` n `27`; metal avg `-0.0525` n `21`; unknown avg `177.5712` n `1234`
- 24h: commodity avg `-0.1561` n `13`; crypto_alt avg `-2.7757` n `240`; crypto_major avg `-4.6666` n `8`; equity avg `3.1813` n `169`; fx avg `-0.1599` n `6`; index avg `0.26` n `27`; metal avg `0.6206` n `21`; unknown avg `264.4866` n `1002`

## Correlations

- flow_alert_score -> commodity_forward_1h_return_pct: corr `0.1244`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `0.0925`, n `668`, weak_sample_signal
- risk_on_score -> crypto_major_forward_1h_return_pct: corr `0.0923`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `0.0871`, n `668`, weak_sample_signal
- market_context_score -> crypto_major_forward_1h_return_pct: corr `0.0794`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0674`, n `668`, weak_sample_signal
- risk_on_score -> unknown_forward_1h_return_pct: corr `0.0576`, n `668`, weak_sample_signal
- risk_on_score -> crypto_alt_forward_1h_return_pct: corr `0.0557`, n `668`, weak_sample_signal
- risk_on_score -> fx_forward_1h_return_pct: corr `0.0514`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0497`, n `668`, weak_sample_signal
