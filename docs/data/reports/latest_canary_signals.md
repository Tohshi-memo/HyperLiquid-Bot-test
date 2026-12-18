# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-18T18:22:30.738931+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `3.3467` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `3.109` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.

## Class Returns

- 15m: commodity avg `-0.0244` n `13`; crypto_alt avg `0.018` n `240`; crypto_major avg `0.3026` n `8`; equity avg `0.1758` n `170`; fx avg `0.0005` n `6`; index avg `0.0214` n `27`; metal avg `-0.0029` n `21`; unknown avg `0.9639` n `1281`
- 1h: commodity avg `0.0503` n `13`; crypto_alt avg `0.5994` n `240`; crypto_major avg `0.94` n `8`; equity avg `0.02` n `170`; fx avg `-0.0106` n `6`; index avg `-0.0157` n `27`; metal avg `0.1297` n `21`; unknown avg `1.0076` n `1259`
- 4h: commodity avg `0.0055` n `13`; crypto_alt avg `2.4828` n `240`; crypto_major avg `3.3522` n `8`; equity avg `1.9345` n `170`; fx avg `-0.0667` n `6`; index avg `0.1724` n `27`; metal avg `0.2432` n `21`; unknown avg `31.7751` n `1245`
- 24h: commodity avg `0.1179` n `13`; crypto_alt avg `0.142` n `240`; crypto_major avg `-0.3982` n `8`; equity avg `0.8331` n `170`; fx avg `-0.0255` n `6`; index avg `0.091` n `27`; metal avg `-0.2872` n `21`; unknown avg `-1.7557` n `1107`

## Correlations

- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.1208`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_major_forward_1h_return_pct: corr `0.1142`, n `668`, weak_sample_signal
- polymarket_volume_24h -> commodity_forward_1h_return_pct: corr `-0.1121`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.085`, n `668`, weak_sample_signal
- flow_alert_score -> commodity_forward_1h_return_pct: corr `-0.08`, n `668`, weak_sample_signal
- flow_alert_score -> fx_forward_1h_return_pct: corr `-0.0787`, n `668`, weak_sample_signal
- risk_on_score -> equity_forward_1h_return_pct: corr `0.0778`, n `668`, weak_sample_signal
- market_context_score -> equity_forward_1h_return_pct: corr `0.075`, n `668`, weak_sample_signal
- news_risk_score -> crypto_major_forward_1h_return_pct: corr `-0.0745`, n `668`, weak_sample_signal
- polymarket_volume_24h -> crypto_alt_forward_1h_return_pct: corr `0.0721`, n `668`, weak_sample_signal
