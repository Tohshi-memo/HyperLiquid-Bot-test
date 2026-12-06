# Latest Canary Signals

These are early-warning indicators for cross-market relationships. They are hypotheses to test, not trade signals by themselves.

- Updated: `2026-12-06T13:22:31.485294+00:00`
- Correlation status: `ready`
- Asset price records: `672`
- Minimum samples for correlation: `24`

## Current Signals

- 4h_crypto_metal_divergence: score `3.8272` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 4h_commodity_crypto_divergence: score `3.7885` - Commodity perps and crypto are moving differently; check macro-linked stress.
- 4h_crypto_equity_divergence: score `3.2219` - Crypto majors and equity perps are diverging; watch lead/lag rotation.
- 1h_crypto_metal_divergence: score `1.7832` - Crypto majors and metals are diverging; useful for risk/hedge regime checks.
- 1h_crypto_equity_divergence: score `1.5443` - Crypto majors and equity perps are diverging; watch lead/lag rotation.

## Class Returns

- 15m: commodity avg `-0.0237` n `13`; crypto_alt avg `-0.1047` n `240`; crypto_major avg `-0.4431` n `8`; equity avg `0.024` n `169`; fx avg `0.005` n `6`; index avg `0.0017` n `27`; metal avg `-0.0007` n `21`; unknown avg `171.1874` n `1269`
- 1h: commodity avg `0.0747` n `13`; crypto_alt avg `1.0554` n `240`; crypto_major avg `1.8012` n `8`; equity avg `0.2569` n `169`; fx avg `0.0148` n `6`; index avg `0.0348` n `27`; metal avg `0.018` n `21`; unknown avg `167.2058` n `1255`
- 4h: commodity avg `0.0808` n `13`; crypto_alt avg `3.0516` n `240`; crypto_major avg `3.8693` n `8`; equity avg `0.6474` n `169`; fx avg `-0.0135` n `6`; index avg `0.0819` n `27`; metal avg `0.0421` n `21`; unknown avg `54.3798` n `1183`
- 24h: commodity avg `0.1613` n `13`; crypto_alt avg `9.3309` n `240`; crypto_major avg `10.438` n `8`; equity avg `2.1838` n `169`; fx avg `0.0712` n `6`; index avg `0.1136` n `27`; metal avg `0.1609` n `21`; unknown avg `71.399` n `1077`

## Correlations

- flow_alert_score -> fx_forward_1h_return_pct: corr `0.1447`, n `668`, weak_sample_signal
- polymarket_volume_24h -> fx_forward_1h_return_pct: corr `0.1176`, n `668`, weak_sample_signal
- news_risk_score -> fx_forward_1h_return_pct: corr `0.1106`, n `668`, weak_sample_signal
- news_risk_score -> metal_forward_1h_return_pct: corr `0.1025`, n `668`, weak_sample_signal
- market_context_score -> metal_forward_1h_return_pct: corr `-0.0974`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_alt_forward_1h_return_pct: corr `0.0946`, n `668`, weak_sample_signal
- flow_alert_score -> metal_forward_1h_return_pct: corr `-0.0912`, n `668`, weak_sample_signal
- flow_alert_score -> crypto_major_forward_1h_return_pct: corr `0.0877`, n `668`, weak_sample_signal
- market_context_score -> fx_forward_1h_return_pct: corr `-0.0746`, n `668`, weak_sample_signal
- polymarket_volume_24h -> index_forward_1h_return_pct: corr `-0.0718`, n `668`, weak_sample_signal
