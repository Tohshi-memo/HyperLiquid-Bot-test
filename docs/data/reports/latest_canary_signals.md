# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T12:22:23.924179+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_commodity_crypto_divergence: score `2.044` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_metal_divergence: score `1.9873` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_crypto_equity_divergence: score `1.6149` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `0.0023` n `13`; crypto_alt avg `0.2944` n `240`; crypto_major avg `0.5771` n `8`; equity avg `0.0331` n `169`; fx avg `0.0017` n `6`; index avg `0.0076` n `27`; metal avg `0.0073` n `21`; unknown avg `0.9942` n `1259`
- 1h: commodity avg `0.0058` n `13`; crypto_alt avg `0.7873` n `240`; crypto_major avg `0.6297` n `8`; equity avg `-0.0907` n `169`; fx avg `0.0023` n `6`; index avg `0.0022` n `27`; metal avg `0.0056` n `21`; unknown avg `1.4437` n `1245`
- 4h: commodity avg `-0.016` n `13`; crypto_alt avg `2.2864` n `240`; crypto_major avg `2.028` n `8`; equity avg `0.4131` n `169`; fx avg `-0.0269` n `6`; index avg `0.0424` n `27`; metal avg `0.0407` n `21`; unknown avg `215.7415` n `1185`
- 24h: commodity avg `0.064` n `13`; crypto_alt avg `5.5336` n `240`; crypto_major avg `5.7692` n `8`; equity avg `0.9097` n `169`; fx avg `0.0488` n `6`; index avg `-0.0098` n `27`; metal avg `0.0874` n `21`; unknown avg `68.2594` n `1075`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1365`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.104`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1021`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.0991`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0959`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0943`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0886`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0865`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.081`, n `668`, weak_sample_signal
- risk_on_score -> metal_forward_1h_return_pct: corr `-0.0714`, n `668`, weak_sample_signal
